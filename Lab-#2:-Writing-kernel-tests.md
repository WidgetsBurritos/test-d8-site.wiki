## Problem Statement

In [Lab 1](./Lab-%231:--Writing-unit-tests) you fixed an issue with [_MyMessageController_](/WidgetsBurritos/test-d8-site/blob/9e9ce5711f4f291dfd7792cc5f8f8b29499672ed/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php) and added some basic unit test coverage to confirm the correct string was returned to the user. While you were fixing the code, you noticed the controller conditionally writes messages to the system log through a custom log service, if that feature is turned on in the admin panel. You want to verify that your controller and log service are working together as expected in these various conditions.

## The Decision: Write a Kernel Test

For this, you will need an integration test to confirm [_`MyMessageController`_](/WidgetsBurritos/test-d8-site/blob/a40aeaa575c31d499f0b8491731b1839009b1cd4/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php) and [_`MyLogger`_](/WidgetsBurritos/test-d8-site/blob/a40aeaa575c31d499f0b8491731b1839009b1cd4/web/modules/custom/my_testing_module/src/Logger/MyLogger.php) are all working correctly together. You decide to use a kernel test here. Another smart choice!

We want to add kernel tests to cover the following eight scenarios (Don't worry. It sounds like a lot, but once we figure out one, the rest is mostly just copy/paste with minor tweaks):
1. Tests admin user messages are properly logged if logging enabled.
2. Tests admin user messages aren't logged if logging disabled.
3. Tests `my super secret privilege` user messages are properly logged if logging enabled.
4. Tests `my super secret privilege` user messages aren't logged if logging disabled.
5. Tests `yet another privilege` user messages are properly logged if logging enabled.
6. Tests `yet another privilege` user messages aren't logged if logging disabled.
7. Tests regular user messages are properly logged if logging enabled.
8. Tests regular user messages aren't logged if logging disabled.

## Writing the Kernel Tests

1. Create `my_testing_module/tests/src/Kernel/Controller/MyMessageControllerTest.php`
2. Let's start with a very basic kernel test:
    ```php
    <?php
    
    namespace Drupal\Tests\my_testing_module\Kernel\Controller;
    
    use Drupal\KernelTests\KernelTestBase;
    use Drupal\my_testing_module\Controller\MyMessageController;
    
    /**
     * Tests the functionality of my message controller.
     *
     * @group my_testing_module
     */
    class MyMessageControllerTest extends KernelTestBase {
    
      /**
       * This is a temporary test just to ensure things are working as expected.
       */
      public function testKernelTestIsWorking() {
        $this->assertEquals('a', 'a');
      }
    
    }
    ```
3. Let's verify we can actually run this test:
    ```shell
    php ./web/core/scripts/run-tests.sh --color --verbose --class 'Drupal\Tests\my_testing_module\Kernel\Controller\MyMessageControllerTest'
    ```

    If everything is set up correctly we should see: 

    ```
    ---- Drupal\Tests\my_testing_module\Kernel\Controller\MyMessageControllerTest ----
    

    Status    Group      Filename          Line Function                            
    --------------------------------------------------------------------------------
    Pass      Other      MyMessageControll   17 Drupal\Tests\my_testing_module\Kern
    ```
4. We know we're going need to install a few modules for our test. The more modules you install in a test, the longer it will take to run, so it's best to keep this lean. As such, you should just start with the module you're absolutely sure you need and then build on from there. In this particular case, you add the following to your class:
    ```php
    public static $modules = ['my_testing_module', 'dblog', 'user'];
    ```
    - `my_testing_module` is needed because it's the main module under test
    - `dblog` is needed because it's the module that handles logging
    - `user` is needed because the results are dependent on user permissions
5. Delete the temporary `testKernelTestIsWorking()`
6. Add a new method for our first test case:
    ```
      /**
       * Tests admin user messages are properly logged, if logging enabled.
       *
       * @covers \Drupal\my_testing_module\Controller\MyMessageController::displayMessage
       */
      public function testGetMessageForAdminUserLogsMessagesWhenSet() {

      }
    ```
7. Add the following to the test method to attempt to set the appropriate system configuration to enable logging:
    ```
    // Enable logging.
    $this->config(MyMessageController::SETTINGS)
      ->set('log_users', TRUE)
      ->save();
    ```
8. At this point, let's try rerunning the test again. You should see an error like this:
    ```
    1)
    Drupal\Tests\my_testing_module\Kernel\Controller\MyMessageControllerTest::testGetMessageForAdminUserLogsMessagesWhenSet
    Drupal\Core\Config\Schema\SchemaIncompleteException: No schema for
    my_testing_module.settings
    ```
    Any module that uses configuration settings in kernel tests need to have a configuration schema defined. We won't spend time in this training going over how configuration schemas works, but read [Configuration schema/metadata on Drupal.org](https://www.drupal.org/docs/8/api/configuration-api/configuration-schemametadata) if you have further questions about it. 
9. For now, we can solve this problem by defining a schema for our module settings. To do so, create `my_testing_module/config/schema/my_testing_module.schema.yml` and set file contents to:
    ```
    my_testing_module.settings:
      type: config_object
      label: 'My Testing Module settings'
      mapping:
        log_users:
          type: boolean
          label: 'Log Users?'
    ```
10. If we rerun the tests now, they should pass again.
11. Next, we want to attempt to create an admin user. To add users in entity tests, we have a few different ways of doing it. We can either swap `KernelTestBase` to `EntityKernelTestBase` and use methods there to do it, or we can make use of the [`UserCreationTrait`](https://api.drupal.org/api/drupal/core%21modules%21user%21tests%21src%21Traits%21UserCreationTrait.php/trait/UserCreationTrait/8.7.x) provided by core. Since users are the only entities we'll be working with we'll stick with the Trait for now, but you should definitely experiment with `EntityKernelTestBase` in the future. 

    - Add this `use` statement for the trait to the top of the file:
      ```
      use Drupal\Tests\user\Traits\UserCreationTrait;
      ```
    - Use the trait for our test class:
      ```
      use UserCreationTrait;
      ```

    - Setup the admin user:
      ```
      // Setup Admin User (UID=1).
      $this->setUpCurrentUser(['uid' => 1]);
      $controller = MyMessageController::create($this->container);
      ```
12. If we rerun the test again we should see an error like this:
    ```
    Caused by
    PDOException: SQLSTATE[HY000]: General error: 1 no such table:
    test10251640.watchdog
    ```

    While we installed the `dblog` module previously, we never actually created the database tables. 
13. To create the `watchdog` table, add a setUp() method to our test:

    ```
      /**
       * {@inheritdoc}
       */
      protected function setUp() {
        parent::setUp();
        $this->installEntitySchema('user');
        $this->installSchema('dblog', ['watchdog']);
      }
    ```
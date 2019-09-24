## Problem Statement

As a new maintainer of the `my_testing_module` module, you've just discovered something wrong with [_MyMessageControllerTest::getMessageForUser()_](https://github.com/WidgetsBurritos/test-d8-site/blob/master/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php).

* It's supposed to show a message for any authenticated users that says: "You are logged in"
  * It's actually showing "You might be logged in" instead.
* It's supposed to show a message for users with the _my super secret_ privilege permission that says: "You are super special."
  * It's actually showing "You aren't all that special." instead.
* It's supposed to show a message for users with the _yet another privilege_ permission that says "You have yet another privilege."
  * This part is working.
* If multiple scenarios apply, it should show all of the above messages.
  * It's actually just showing the first message it encounters.

## The Proposed Fix

To fix it, you are proposing changing the code from this:
```php
  /**
   * Retrieves the message for the specified user.
   *
   * @param \Drupal\Core\Session\AccountInterface $user
   *   User account.
   *
   * @return \Drupal\Core\StringTranslation\TranslatableMarkup
   *   User message.
   */
  public function getMessageForUser(AccountInterface $user) {
    if ($user->hasPermission('my super secret privilege')) {
      $this->log('info', 'super secret privilege granted');
      return $this->t("You aren't all that special.");
    }
    elseif ($user->hasPermission('yet another privilege')) {
      $this->log('info', 'yet another privilege granted');
      return $this->t('You have yet another privilege.');
    }
    else {
      $this->log('warning', 'unprivileged access');
    }
    return $this->t('You might be logged in.');
  }
```

To this:
```php
  /**
   * Retrieves the message for the specified user.
   *
   * @param \Drupal\Core\Session\AccountInterface $user
   *   User account.
   *
   * @return \Drupal\Core\StringTranslation\TranslatableMarkup
   *   User message.
   */
  public function getMessageForUser(AccountInterface $user) {
    $messages = [$this->t('You are logged in.')];
    $has_elevated_permission = FALSE;
    if ($user->hasPermission('my super secret privilege')) {
      $this->log('info', 'super secret privilege granted');
      $has_elevated_permission = TRUE;
      $messages[] = $this->t('You are special.');
    }
    if ($user->hasPermission('yet another privilege')) {
      $this->log('info', 'yet another privilege granted');
      $has_elevated_permission = TRUE;
      $messages[] = $this->t('You have yet another privilege.');
    }
    if (!$has_elevated_permission) {
      $this->log('warning', 'unprivileged access');
    }
    return implode('<br>', $messages);
  }
```

*Note: For now you can safely assume the user is actually logged in to begin with. We will deal with that particular scenario in a later lab.*

## Deciding What to Test

You decide just fixing the problem isn't enough. You want to add unit test coverage to ensure this code doesn't break again. Great decision!

Fortunately, there's already a [Unit/Controller/MyMessageControllerTest](web/modules/custom/my_testing_module/tests/src/Unit/Controller/MyMessageControllerTest.php) that covers this class, so we don't have to start from scratch. We want to add tests for the following four conditions:

1. The user only has the `my super secret privilege` permission.
2. The user only has the `yet another privilege` permission.
3. The user has both of the permissions set.
4. The user doesn't have any of these permissions set.

## Running the Tests

Before we begin, let's ensure the existing test is working as expected. We can do so by running this command:
```bash
php ./web/core/scripts/run-tests.sh --color --class 'Drupal\Tests\my_testing_module\Unit\Controller\MyMessageControllerTest'
```

This should generate the following response:

```
Drupal test run
---------------

Tests to be run:
  - Drupal\Tests\my_testing_module\Unit\Controller\MyMessageControllerTest

Test run started:
  Tuesday, September 24, 2019 - 04:06

Test summary
------------

Drupal\Tests\my_testing_module\Unit\Controller\MyMessageCont   1 passes                                      

Test run duration: 0 sec
```

If it doesn't please ensure you followed all of the steps in the [Getting Started documentation](https://github.com/WidgetsBurritos/test-d8-site#getting-started)

## Reviewing the Existing Tests

Before writing any new tests for this class, let's take a look at what is already here:
1. ```public function setUp()```
    - `$this->user` is a mock user account that will always show the name "John Doe"
    - `$this->config_factory` is a mock config factory that always returns `FALSE`
    - `$this->logger` is a mock logging service
    - We're also calling `$this->setStringTranslation($this->getStringTranslationStub())`, which is a mechanism for mocking `$this->t()` methods.
2. ```public function testTitleShowsCurrentUser()```
    - `$controller` is instantiated using mock variables defined in `setUp()`
    - The same translation stub that we set on `$this` is getting set on `$controller`.
    - We then set the expectation that `$controller->title()` will say 'Hi John Doe.'

## Writing the Tests

1. Create a new unit test method.
    ```php
    /**
     * Test super secret privilege returns correct messages.
     *
     * @cover MyMessageController::getMessageForUser().
     */
    public function testGetMessageForSuperSecretUserShowsCorrectMessages() {
    }
    ```php
2. Instantiate the controller in our test.
    ```
    $controller = new MyMessageController($this->user, $this->config_factory, $this->logger);
    ```
## Problem Statement

Oh no! You've just discovered a pretty major security flaw in your module. Unauthenticated users can access `/my-message` even though this functionality was supposed to be accessible for authenticated users. 

## The Proposed Fix

To fix it, you are proposing changing the route in `my_testing_module.routing.yml` from:
```yaml
my_testing_module.my_message:
  path: 'my-message'
  defaults:
    _controller: '\Drupal\my_testing_module\Controller\MyMessageController::displayMessage'
    _title_callback: '\Drupal\my_testing_module\Controller\MyMessageController::title'
  requirements:
    _permission: 'access content'
```
To this:
```yaml
my_testing_module.my_message:
  path: 'my-message'
  defaults:
    _controller: '\Drupal\my_testing_module\Controller\MyMessageController::displayMessage'
    _title_callback: '\Drupal\my_testing_module\Controller\MyMessageController::title'
  requirements:
    _role: 'authenticated'
```

## The Decision: Write a Functional Test

You decide just fixing the problem isn't enough. You want to add functional test coverage to ensure this code doesn't break again. Yet another great move!

Upon digging you discover there's already a functional test present in [`tests/src/Functional/MyFunctionalTest.php`](/test-d8-site/blob/master/web/modules/custom/my_testing_module/tests/src/Functional/MyFunctionalTest.php).

You determine you only need one additional test case:
- Ensuring authenticated users receive a 403 status code when attempting to access the route.

## Running the Tests

Before we begin, let's ensure the existing test is working as expected. We can do so by running this command:
```bash
php ./web/core/scripts/run-tests.sh --color --verbose --url http://localhost:8888 --class 'Drupal\Tests\my_testing_module\Functional\MyFunctionalTest'
```

_Note: This type we had to add `--url http://localhost:8888` to the command as functional tests require a valid URL base to test against. Passing that parameter into unit/kernel tests is harmless, so you could always write the command as written above. 

The response should contain the following text:

```
---- Drupal\Tests\my_testing_module\Functional\MyFunctionalTest ----


Status    Group      Filename          Line Function                            
--------------------------------------------------------------------------------
Pass      Other      MyFunctionalTest.   44 Drupal\Tests\my_testing_module\Func
```

If it doesn't please ensure you followed all of the steps in the [Getting Started documentation](https://github.com/WidgetsBurritos/test-d8-site#getting-started)

## Writing the Test
TODO
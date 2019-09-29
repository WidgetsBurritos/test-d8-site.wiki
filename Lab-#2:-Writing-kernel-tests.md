## Problem Statement

In [Lab 1](./Lab-%231:--Writing-unit-tests) you fixed an issue with [_MyMessageController_](/WidgetsBurritos/test-d8-site/blob/9e9ce5711f4f291dfd7792cc5f8f8b29499672ed/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php) and added some basic unit test coverage to confirm the correct string was returned to the user. While you were fixing the code, you noticed the controller is writing messages to the system log through a custom log service. You want to verify that your controller and the log service are working together as expected. 

## The Decision: Write a Kernel Test

For this, you will need an integration test to confirm [_`MyMessageController`_](/WidgetsBurritos/test-d8-site/blob/a40aeaa575c31d499f0b8491731b1839009b1cd4/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php) and [_`MyLogger`_](/WidgetsBurritos/test-d8-site/blob/a40aeaa575c31d499f0b8491731b1839009b1cd4/web/modules/custom/my_testing_module/src/Logger/MyLogger.php) are all working correctly together. You decide to use a kernel test here. Another smart choice!

## Running the Tests

You discover there is already one other Kernel test available in this module, [_MyLoggerTest_](/WidgetsBurritos/test-d8-site/blob/a40aeaa575c31d499f0b8491731b1839009b1cd4/web/modules/custom/my_testing_module/tests/src/Kernel/Logger/MyLoggerTest.php), which confirms the custom logging service interacts with the database as expected. 

Before we begin, let's ensure this existing test is working as expected. We can do so by running this familiar looking command:
```bash
php ./web/core/scripts/run-tests.sh --color --verbose --class 'Drupal\Tests\my_testing_module\Kernel\Logger\MyLoggerTest'
```

The response should contain the following text:

```
---- Drupal\Tests\my_testing_module\Kernel\Logger\MyLoggerTest ----


Status    Group      Filename          Line Function                            
--------------------------------------------------------------------------------
Pass      Other      MyLoggerTest.php    50 Drupal\Tests\my_testing_module\Kern
```

If it doesn't please ensure you followed all of the steps in the [Getting Started documentation](https://github.com/WidgetsBurritos/test-d8-site#getting-started)








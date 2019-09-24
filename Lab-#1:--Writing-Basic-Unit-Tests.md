**Problem Statement:**

As a maintainer of the `my_testing_module` module, you've just discovered something wrong with [_MyMessageControllerTest::getMessageForUser()_](https://github.com/WidgetsBurritos/test-d8-site/blob/master/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php).

* Shows a message for any authenticated users that says: "You are logged in"
  * It's actually showing "You might be logged in" instead.
* Shows a message for users with the my super secret privilege permission that says: "You are super special."
  * It's actually showing "You aren't all that special." instead.
* Shows a message for users with the yet another privilege permission that says "You have yet another privilege."
* If multiple scenarios apply, it should should all of the above messages.
  * It's actually only showing one of these messages.

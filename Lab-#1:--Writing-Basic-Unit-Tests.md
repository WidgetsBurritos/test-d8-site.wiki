**Problem Statement:**

As a maintainer of the `my_testing_module` module, you've just discovered something wrong with [_MyMessageControllerTest::getMessageForUser()_](https://github.com/WidgetsBurritos/test-d8-site/blob/master/web/modules/custom/my_testing_module/src/Controller/MyMessageController.php).

* It's supposed to show a message for any authenticated users that says: "You are logged in"
  * It's actually showing "You might be logged in" instead.
* It's supposed to show a message for users with the _my super secret_ privilege permission that says: "You are super special."
  * It's actually showing "You aren't all that special." instead.
* It's supposed to show a message for users with the _yet another privilege_ permission that says "You have yet another privilege."
  * This part is working.
* If multiple scenarios apply, it should show all of the above messages.
  * It's actually just showing the first message it encounters.

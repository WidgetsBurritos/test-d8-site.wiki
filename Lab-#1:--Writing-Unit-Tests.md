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


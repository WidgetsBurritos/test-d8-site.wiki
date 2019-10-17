## Problem Statement

Your stakeholders weren't extremely thrilled to find out your system had these security vulnerabilities. They want to be assured that this won't happen again, but since they aren't developers, they don't understand any of your PHP-based tests.

## The Decision: Write User Acceptance Tests

Write some very simple acceptance tests with behat to prove this issue has been resolved once and for all.

## Writing the Acceptance Test

1. Create a new file called `features/drupal/my-message.feature`.
2. Define the feature and add a description:
    ```gherkin
    Feature: My Message
    
      Verify that the "My Message" route correctly handles user roles.
    ```
3. Add a scenario verifying unauthenticated users:
    ```gherkin
      Scenario: Verified unauthenticated users
        Given I am on "/my-message"
        Then the response status code should be 403
        And the response should contain "You are not authorized to access this page."
        And the response should not contain "You are logged in"
        And the response should not contain "You are special"
        And the response should not contain "You have yet another privilege"
    ```
4. Run the behat tests
     ```bash
     BEHAT_PARAMS='{"extensions" : {"Behat\\MinkExtension" : {"base_url" : "http://localhost:8888"}}}' ./vendor/bin/behat
     ```
     If all went well all of the tests should still be passing. 
5. Add a scenario checking for the `my super secret privilege` permission: 
     ```bash
       Scenario: Verify users with "my super secret privilege"
         Given I am logged in as a user with the "my super secret privilege" permission
         And I am on "/my-message"
         Then the response status code should be 200
         And the response should contain "You are logged in"
         And the response should contain "You are special"
         And the response should not contain "You have yet another privilege"
     ```
6. Rerun the tests. You should see a failure like this: 
    ```
      No ability to create roles in Drupal\Driver\BlackboxDriver. Put `@api` into your feature and add an API driver (ex: `api_driver: drupal`) in behat.yml. (Drupal\Driver\Exception\UnsupportedDriverActionException)
    ```
7. Add `@api` above the scenario and try again. The tests should pass this time. 
8. Add tests for users with these permissions as well: 
    - `yet another privilege`
    - `access content`
    - `yet another privilege` + `my super secret privilege`
9. At this point you should realize you are repeating a lot of the same code in your scenarios. Try to rewrite these scenarios using a scenario outline instead.
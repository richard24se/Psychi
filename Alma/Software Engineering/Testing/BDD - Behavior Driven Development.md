# BDD - Behavior Driven Development 🎭

> Tests que describen comportamiento.

---

## behave

```bash
pip install behave
```

---

## Feature File

```gherkin
# features/login.feature
Feature: User Login
  As a user
  I want to login to my account
  So that I can access my dashboard

  Scenario: Successful login
    Given a registered user with email "john@example.com"
    And the user has password "secret123"
    When I submit the login form
    Then I should be redirected to dashboard
    And I should see "Welcome, John"

  Scenario Outline: Invalid login
    Given an invalid <credential>
    When I submit the login form
    Then I should see "<error_message>"

    Examples:
      | credential | error_message       |
      | email      | Invalid email       |
      | password   | Invalid password    |
```

---

## Step Definitions

```python
# features/steps/login_steps.py
from behave import given, when, then


@given('a registered user with email "{email}"')
def step_impl(context, email):
    context.user = create_user(email=email)


@given('the user has password "{password}"')
def step_impl(context, password):
    context.password = password


@when('I submit the login form')
def step_impl(context):
    context.response = login(
        email=context.user.email,
        password=context.password
    )


@then('I should be redirected to dashboard')
def step_impl(context):
    assert context.response.status_code == 302
    assert "/dashboard" in context.response.headers["Location"]
```

---

## Run

```bash
behave
behave --tags=@smoke
behave features/login.feature
```

---

## Conceptos Relacionados

- [[TDD - Test Driven Development]] - TDD
- [[Pytest Advanced]] - Testing
- [[Integration Testing]] - Integration
- [[Software Engineering]] - Índice

---

*"Describe behavior, then implement."*

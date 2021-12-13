# Final exam o(--(
[Part 1: Gherkin style test](https://github.com/GifperTC/VAV2021-final/wiki/_new#part-1-gherkin-style-test)

[Part 2: Web app test](https://github.com/GifperTC/VAV2021-final/wiki/_new#part-2-web-app-test)

## Links
* [Final exam topics](https://docs.google.com/document/d/133OsuU157Iw04JUrTW8YQQXoVyDvM8kelU0y_LlAdug/edit#)
* [Jim’s VAV2021 repo](https://github.com/VAV2021/VAV2021)
* [Cucumber midterm snippet from Zezay](https://github.com/KU-SKE17/Software-Process-lecture/wiki/Midterm-Code)
* [World class government](https://github.com/WorldClassProgrammers/Government-APIs)

## refs
[Github API for Java](https://github-api.kohsuke.org/)

[Coursera cucumber](https://www.coursera.org/learn/black-box-white-box-testing/home/week/3)

[Github Auth](https://dev.to/gr2m/github-api-authentication-personal-access-tokens-53kd)

[Cucumber](https://www.tutorialspoint.com/cucumber/cucumber_scenario_outline.htm)

[More cucumber](https://cucumber.io/docs/guides/10-minute-tutorial/#write-a-scenario)

## Part 1: Gherkin style test

Github API

[Overview](https://docs.github.com/en/rest/overview/resources-in-the-rest-api)

[Getting started](https://docs.github.com/en/rest/guides/getting-started-with-the-rest-api)

1. Create access token

[In Here](https://github.com/settings/tokens)

Scope -> repo

2. Install help plugin in IntelliJ

* Gherkin
* Cucumber for Java

Example .feature file from Jim

```Gherkin
Scenario Outline: An authenticated user can get email address of a Github acct.
  This is a test of the Github /users/{username} API endpoint.
  Given I am an authenticated user
   When I query the user data for <username>
   Then the email is <email>
    And the name is "<name>"
  Examples:
    | username       | email                | name                 |
    | fatalaijon     | fatalaijon@gmail.com | Jon Fatalai          |
    | parujr         | null                 | Paruj Ratanaworabhan |
```

## Part 2: Web app test

Old Homework

TBA ()

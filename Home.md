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
# ZAZAYS NOTE
# Final

## Github REST API

[document guides](https://docs.github.com/en/rest/guides/getting-started-with-the-rest-api)

### Testing setup

bash
% curl https://api.github.com/zen

# output
> Approachable is better than simple.

### Get a profile

bash
# GET /users/$username -> JSON
% curl https://api.github.com/users/$username
# or (add -i flag to include headers)
% curl -i https://api.github.com/users/$username

# output1

Any headers beginning with X- are custom headers, and are not included in the HTTP spec.

## Authentication

- to add limit requests per hour
- to get more information of other user

### Using password

bash
# use -u flag to set 'your' username (also need -i flag)
% curl -i -u zezay https://api.github.com/users/$username

output not different from output1

### Using access tokens

generate $token from https://github.com/settings/tokens (`$username` account)

bash
# get other profile
curl -i -u zezay:$token https://api.github.com/users/$username
# get your own profile
curl -i -u zezay:$token https://api.github.com/user

output different depend on generated $token

## Repositories

Get /repos -> all repositories

Get /repos/$repo_name -> Only that repository

note. following command no need -i flag

bash
# get from username
% curl -i https://api.github.com/users/$username/repos
# (there is a 'type' parameter that can filter the repositories)
$ curl -i "https://api.github.com/users/$username/repos?type=owner"
# or
% curl -i -H "Accept: application/vnd.github.v3+json" https://api.github.com/users/$username/repos

# get from token
% curl -i -H "Authorization: token $token" https://api.github.com/user/repos

## Part 2: Web app test

Old Homework

TBA ()

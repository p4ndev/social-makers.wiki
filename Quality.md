[Gherkin syntax](https://cucumber.io/docs/gherkin/reference/) for all tests purposes - unit, integration and e2e.

![bdd-example](https://user-images.githubusercontent.com/25556669/226498113-1edae79a-7216-4854-922b-f91cfd21f5c8.jpg)

Everything must be written be using BDD concepts (ubiquitous language).

[Click here](https://github.com/users/p4ndev/projects/3) to check the kanban.

# Feature prefix

_SMTC_- Social Makers Test Cases

**.NET** files should follow:

`/SUT/{section-name}.cs` inside a project with `{domain}.Integration` or `{domain}.Unit`

![ex1](https://user-images.githubusercontent.com/25556669/226497742-191cdb59-c444-44df-aaf8-cfa3c5ffa1e8.png)

**Angular** files should follow:

`{component-name}.SMTC{NUMBER}.spec.ts` inside **same folder** of what we're **testing**.

![ex0](https://user-images.githubusercontent.com/25556669/226497730-9700fbda-6555-4f58-b0d2-e54b3f878c62.png)

`{component-name}.SMTC{NUMBER}.cy.ts` inside **same folder** of what we're **testing** (integration or e2e purposes).

![cy-files](https://user-images.githubusercontent.com/25556669/226709884-91f6daea-3ec1-4f04-ba40-acbde5e9a04d.jpg)

# Karma + Jasmine

Consider for unit and integration tests.

![jasmine-karma](https://user-images.githubusercontent.com/25556669/226711227-2743fc6b-9932-41f0-a3cc-1689b2f41fbf.jpg)

# Cypress

Consider only for end to end with integration concepts - must have local angular project running on port 4200.

![cypress-example](https://user-images.githubusercontent.com/25556669/226702142-07c24722-2aeb-485c-818d-58b489b6a0d8.jpg)

# xUnit

Main project and library used for unit and integration tests.

# Moq

Consider for stub, fake, mock, spy....even this library distorce the meaning of it all.

# Examples

## Unit test 

![service-unit](https://user-images.githubusercontent.com/25556669/225798531-3b2751ec-077f-4c84-b9c3-9135e5964559.jpg)

## Integration test

![controller-integration](https://user-images.githubusercontent.com/25556669/225798493-943bdddb-a5b6-408c-9ef9-a6dea85ebc38.jpg)

## Headless

Everything should be executed on its **project folder**

### Jasmine + Karma

`ng test --browsers ChromeHeadless`

![jasmine-karma-2](https://user-images.githubusercontent.com/25556669/226716641-3b766ea5-d98f-43e6-862e-d8bc04fc944a.jpg)

### Cypress

`npx cypress run --headless`

![cypress](https://user-images.githubusercontent.com/25556669/226716719-e70c2814-d50f-4a96-b992-749cd2a6256d.jpg)

### xUnit

`dotnet test`

![xunit-ut](https://user-images.githubusercontent.com/25556669/226716820-6f396625-7958-40ed-a09c-2c826fc3b619.jpg)

![xunit-it](https://user-images.githubusercontent.com/25556669/226716885-b649a7ad-32f5-4d40-a81e-f68c88c33adf.jpg)

### VSCode Conflit (tests)

Due to conflit of couple libraries, perform an action to use Visual Studio Code.

![vscode-test-settings](https://user-images.githubusercontent.com/25556669/227797557-41e8e487-bbf2-4d95-8a2d-ca63349e9f42.png)

It's necessary to write test codes (unit, integration and end).


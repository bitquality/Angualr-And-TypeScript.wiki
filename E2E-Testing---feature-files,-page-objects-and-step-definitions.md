
**npm run test:e2e**

    "test": "ng test",

**npm run web driver**

`    "webdriver": "node_modules/protractor/bin/webdriver-manager start",`


Running specifc feature file and tags:

**Protractor Config:**

`protractor conf.js --specs=feature-file-1.feature --tags=@onlyRunThis`

tags cli option:

`tags cli option`

`cucumberOpts: {
          tags: '(@Smoke or @Intgr) and (not @Regression)'
 }
`

`exports.config = {`

  `seleniumAddress: 'http://localhost:4444/wd/hub',`

  `specs: ['./e2e/features/*.feature'],`

  `capabilities: {`
    `browserName: 'chrome',`
    `chromeOptions: {`
      `args: ['--disable-extensions'],`
    `},`
  `},`


  `framework: 'custom',`

  `frameworkPath: require.resolve('protractor-cucumber-framework'),`

  `cucumberOpts: {`
    `require: ['./e2e/steps/*.ts'],`
    `tags: ['@AL2-262-invalid-combination'],`
    `strict: true,`
    `format: [`
      `// 'pretty',`
      `// 'pretty: reports/summary.txt',`
      `// 'json: reports/summary.json'`
    `],`
    `dryRun: false,`
    `compiler: [],`
  `},`

  `baseUrl: 'http://localhost:4200/',`

  `onPrepare() {`
    `require('ts-node').register({`
      `project: './e2e/tsconfig.e2e.json',`
    `});`
  `},`
`};`


**login-valid-data.feature**

  `@AL2-262-invalid-combination`

  `Scenario: As an user, login`

    `Given the login portal`

    `when user is on login page`

    `then user will login `

**login-valid-data.steps.ts:**

`import LoginPage from '../page-objects/pages/login-valid-data.po';`

`let loginPage: LoginPage;`


`Given(`
  `() => loginPage.navigateTo(),`
`);`

`When(/user is on login page/, () => {`
  `loginPage.login(USER.loginid,USER.loginpassword);`

`Then('print message {string}', function(var1) {`
  `// Write code here that turns the phrase above into concrete actions`
  `return console.log('Hello Krishna', var1);`
`});`


`Then(/all subsequent pages should follow the experience in English/, () => {`
  `loginPage`
    `.getPrimaryHeaderLabelElement()`
    `.getText()`
    `.then(text => expect(text).to.equal('Welcome'));`


**login-valid-data.po.ts :**


`export default class LoginPage {`
  `navigateTo() {`
    `return browser.get('/login');`
  `}`

  `getPrimaryHeaderLabelElement(){`
    `return element(by.id('headerlabel'));`
  `}`
  `clickSigninButton() {`
    `return element(by.id('signin')).click();`
  `}`
`}`


https://medium.com/@igniteram/e2e-testing-with-protractor-cucumber-using-typescript-564575814e4a

https://www.sitepoint.com/bdd-javascript-cucumber-gherkin/



`Feature: Homepage`
    `As a webiste user`
    `I want to see a pretty homepage`

`Scenario Outline: Homepage Display`
    `Given I am on an ecommerce <website>`
    `When I look at the content`
    `Then I should see a swiper`

`Examples: `
`| Description | website             |`
`| Local       | localhost:9000      |`
`| Development | dev.mysite.com      |`
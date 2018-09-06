Running specifc feature file and tags:

**Protractor Config:**

`protractor conf.js --specs=feature-file-1.feature --tags=@onlyRunThis`

tags cli option:

`tags cli option`

`cucumberOpts: {
          tags: '(@Smoke or @Intgr) and (not @Regression)'
 }
`

exports.config = {

  seleniumAddress: 'http://localhost:4444/wd/hub',

  specs: ['./e2e/features/*.feature'],

  capabilities: {
    browserName: 'chrome',
    chromeOptions: {
      args: ['--disable-extensions'],
    },
  },


  framework: 'custom',

  frameworkPath: require.resolve('protractor-cucumber-framework'),

  cucumberOpts: {
    require: ['./e2e/steps/*.ts'],
    tags: ['@AL2-262-invalid-combination'],
    strict: true,
    format: [
      // 'pretty',
      // 'pretty: reports/summary.txt',
      // 'json: reports/summary.json'
    ],
    dryRun: false,
    compiler: [],
  },

  baseUrl: 'http://localhost:4200/',

  onPrepare() {
    require('ts-node').register({
      project: './e2e/tsconfig.e2e.json',
    });
  },
};


**login-valid-data.feature**

  @AL2-262-invalid-combination

  Scenario: As an user, login

    Given the login portal

    when user is on login page

    then user will login 

**login-valid-data.steps.ts:**

import loginPage from '../page-objects/pages/login-valid-data.po';

let app: loginPage;


Given(
  () => app.navigateTo(),
);

When(/user is on login page/, () => {
  app.login(USER.loginid,USER.loginpassword);

Then('print message {string}', function(var1) {
  // Write code here that turns the phrase above into concrete actions
  return console.log('Hello Krishna', var1);
});

**login-valid-data.po.ts :**


export default class LoginPage {
  navigateTo() {
    return browser.get('/login');
  }

  clickSigninButton() {
    return element(by.id('signin')).click();
  }
}


https://medium.com/@igniteram/e2e-testing-with-protractor-cucumber-using-typescript-564575814e4a

https://www.sitepoint.com/bdd-javascript-cucumber-gherkin/
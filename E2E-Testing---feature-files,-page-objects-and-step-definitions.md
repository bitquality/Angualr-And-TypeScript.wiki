Running specifc feature file and tags:

`protractor conf.js --specs=feature-file-1.feature --tags=@onlyRunThis`

tags cli option:

`tags cli option`

`cucumberOpts: {
          tags: '(@Smoke or @Intgr) and (not @Regression)'
 }
`
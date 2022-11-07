Releases happen automatically whenever you push a tag following `semver` format [link](https://semver.org).

Github action dependency: https://github.com/marketplace/actions/automatic-releases

[How to create a production tsconfig](https://github.com/facebook/create-react-app/issues/6023#issuecomment-466400513)
- The above is so that the Heroku app doesn't try to build the test folder which has missing dev dependencies

## Production

- System: Heroku
  - Heroku also handles `automatic deployment`.

[**Release help**](https://devcenter.heroku.com/articles/getting-started-with-nodejs#deploy-the-app)
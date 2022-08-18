# lighthouse-ci
> https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/getting-started.md#overview

## 安裝
npm install -g @lhci/cli

## 新增 .github/workflows/ci.yml
> https://github.com/apps/lighthouse-ci

## 新增 lighthouserc.js
```js
module.exports = {
  ci: {
    collect: {
      /* Add configuration here */
      url: 'https://rtm-200.dev.ready-sale.com/',
      numberOfRuns: 1
    },
    assert: {
      assertions: {
        'categories:performance': ['warn', {minScore: 1}],
        'categories:accessibility': ['error', {minScore: 1}]
      }
    },
    upload: {
      /* Add configuration here */
      'target': 'temporary-public-storage'
    },
  },
};
```

## 啟動 lhci autorun

## healthcheck
> https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md#healthcheck

## autorun
> https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md#autorun

## collect
> https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md#collect
```shell
  --url                      A URL to run Lighthouse on. Use this flag multiple times to evaluate
                             multiple URLs.
  --staticDistDir            The build directory where your HTML files to run Lighthouse on are
                             located.
  --startServerCommand       The command to run to start the server.
  --startServerReadyPattern  String pattern to listen for started server.
                                                                  [string] [default: "listen|ready"]
  --startServerReadyTimeout  The number of milliseconds to wait for the server to start before
                             continuing                                    [number] [default: 10000]
  --numberOfRuns, -n         The number of times to run Lighthouse.            [number] [default: 3]
```

## Examples
> https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md#examples
```shell
# Basic usage
lhci collect --numberOfRuns=5 --url=https://example.com
# Have LHCI start a server before running
lhci collect --start-server-command="yarn serve" --url=http://localhost:8080/
# Have LHCI use the built-in server on a static directory
lhci collect --staticDistDir=./dist
# Have LHCI use the built-in server and audit a specific URL
lhci collect --staticDistDir=./public --url=http://localhost/products/pricing/
# Run on multiple URLs
lhci collect --url=https://example-1.com --url=https://example-2.com
# Have LHCI start a server and login with puppeteer before running
lhci collect --start-server-command="yarn serve" --url=http://localhost:8080/ --puppeteer-script=./path/to/login-with-puppeteer.js
```

## LHCI Server
> https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/server.md

## 教學文章
> https://ithelp.ithome.com.tw/articles/10266656
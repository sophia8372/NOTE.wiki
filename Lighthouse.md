### lighthouse-ci
https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/getting-started.md#overview
npm install -g @lhci/cli


lighthouserc.js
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


lhci autorun
# Next.js and Express code guide

## Following an API request

Start at [server/index.ts](../server/index.ts), then trace the matching [route](../server/routes/) through [middleware](../server/middleware/) and [controllers](../server/controllers/) to the [models](../server/models/). Compare the response with the code under [pages](../pages/).

## Suggested check

For a changed endpoint, test a valid identifier and an unknown one. Compare status codes and response shapes. For build errors, compare [server TypeScript options](../tsconfig.server.json) with the [root configuration](../tsconfig.json).

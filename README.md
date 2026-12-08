# Angular Quiz Dashboard

A quiz application with a dynamic user dashboard, built to practise component composition, data binding and Angular Material at scale.

## Stack

- Angular 16.1
- Angular Material and the CDK for the UI shell, tables and dialogs
- RxJS for the quiz state and the dashboard aggregates
- TypeScript with strict typing across the models

## Run it locally

```bash
npm install
npm start        # ng serve, http://localhost:4200
npm run build    # production bundle
npm test         # unit tests
```

This is a front-end-only project: the quiz data lives in the app rather than behind an API.

## What is notable

The dashboard is composed from small presentational components that take data as inputs, so the aggregates can be changed without touching the layout. Material's CDK is used directly for the interactive pieces instead of being wrapped in one-off components.

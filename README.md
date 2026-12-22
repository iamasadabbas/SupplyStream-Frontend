# SupplyStream Frontend

Admin panel for a university store. Staff use it to track stock, handle requests from departments, record where products are kept, and decide who can do what. The API is in [SupplyStream-backend](https://github.com/iamasadabbas/SupplyStream-backend).

## What it covers

- Products, companies, types and storage locations
- Department requests and purchase demands, with signature records
- User registration approvals, roles and the tasks each role can perform
- A dashboard with charts

## Run it locally

Start the backend first, then:

```bash
npm install
npm start
```

Set `REACT_APP_BASE_URL` in a `.env` file to the address of the backend.

## Built with

React 18, Redux Toolkit, Material UI, Bootstrap, ApexCharts and Chart.js.

## Team

A university team project. The backend's README lists everyone who worked on it.

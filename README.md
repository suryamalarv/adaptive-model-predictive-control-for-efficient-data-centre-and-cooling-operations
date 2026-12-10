# Adaptive Model Predictive Control for Efficient Data Centre Cooling Operations

An academic project exploring Adaptive Model Predictive Control (MPC) for more efficient data-centre cooling, with a web dashboard for simulation, monitoring, and visualization.

## WECool Dashboard

The repository includes **WECool – Adaptive MPC Cooling Dashboard**, an interactive browser-based frontend.

**[Open the dashboard source](./index.html)**

The dashboard currently includes an in-page simulator that compares an MPC-style controller with a PI-style baseline. It provides controls for operating conditions and disturbances, plus charts and key performance indicators.

### Dashboard features

- Rack inlet temperature monitoring with MPC and baseline comparison.
- Energy, water, and carbon savings indicators.
- Configurable maximum inlet temperature, energy/water/carbon weights, and prediction horizon.
- Simulation speed control.
- Disturbance scenarios: load spike, heatwave, and cooling fault.
- Online model adaptation visualization using Recursive Least Squares (RLS).
- Charts for rack temperature, IT load versus cooling power, and estimated model gain.
- An architecture and API information view.
- Optional REST API mode for integration with a separately deployed backend.

## Frontend technologies

- HTML5
- CSS3
- JavaScript
- Chart.js 4.4.1

Chart.js is loaded from the Cloudflare CDN, so an internet connection is required for the charts to load.

## Running the dashboard locally

1. Clone or download this repository.
2. Open `index.html` in a modern web browser.
3. Select **Start** to run the built-in simulation.
4. Use the controls and disturbance buttons to explore the dashboard.

## Backend integration

The frontend contains an optional API adapter designed to communicate with a backend service. The expected endpoints are:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/telemetry` | Retrieve telemetry records |
| POST | `/api/v1/config` | Send MPC configuration parameters |

The API mode requires a separately running/deployed backend and appropriate CORS configuration. The built-in simulator can be used without the backend.

## Project architecture

The intended system is organized around these components:

1. **Frontend dashboard:** displays telemetry, controls, charts, and performance indicators.
2. **Backend API:** exchanges configuration and telemetry with the frontend.
3. **MPC service / simulation:** implements and evaluates the predictive cooling controller.
4. **Data storage:** can store telemetry, KPI history, and experiment configurations.

The dashboard's in-page simulator is for frontend demonstration and development. It should not be presented as validated real-world data-centre performance.

## Project status

The WECool frontend dashboard is available in this repository. Backend integration and the full project simulation/validation are separate development tasks.

## Future work

- Connect the dashboard to the project backend.
- Integrate the MATLAB/Simulink MPC implementation.
- Validate controller performance using defined datasets and experiments.
- Add documented experimental results and comparison plots.
- Evaluate energy use, water use, carbon impact, and thermal constraint violations.

## References

- Rawlings, J. B., Mayne, D. Q., and Diehl, M. *Model Predictive Control: Theory, Computation, and Design*.
- Åström, K. J., and Wittenmark, B. *Adaptive Control*.
- ASHRAE Technical Committee 9.9. *Thermal Guidelines for Data Processing Environments*.

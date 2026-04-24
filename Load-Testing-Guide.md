
This page explains what load tests are, how they work in this project, and how to run them.
 
## What is Load Testing?
 
Load testing simulates multiple users interacting with the application at the same time. The goal is to understand how the system behaves under stress and identify bottlenecks before they affect real users.
 
In this project we use **k6**, an open-source load testing tool that lets us write test scripts in JavaScript.
 
## Project Structure
 
The load test scripts are located in the `tests/load/` directory:
 
```
tests/load/
├── register.js          # Scenario 1 – 50 concurrent users registering
├── login.js             # Scenario 2 – 50 concurrent users logging in
├── start_game.js        # Scenario 3 – 20 concurrent users starting a bot game
├── run_load_tests.ps1   # Script to run all three tests on Windows
├── run_load_tests.sh    # Script to run all three tests on Linux/Mac
└── results/             # Output files generated after each run (git-ignored)
```
 
## Test Scenarios
 
### Scenario 1 - User Registration (`register.js`)
Simulates 50 concurrent users registering new accounts via `POST /register`. Each virtual user generates a unique username and email to avoid conflicts.
 
### Scenario 2 - User Login (`login.js`)
Simulates 50 concurrent users logging in via `POST /login`. The `setup()` phase creates 10 seed accounts before the test starts, and virtual users log in round-robin across those accounts.
 
### Scenario 3 - Start Bot Game (`start_game.js`)
Simulates 20 concurrent users starting a new bot game via `POST /game/new`. The `setup()` phase registers and logs in a single test user to obtain a JWT token shared by all virtual users.
 
## How the Tests Work
 
Each test follows the same load profile:
 
- **Ramp up**: virtual users increase gradually from 0 to the target number over 10 seconds.
- **Hold**: the target number of virtual users is maintained for 30 seconds.
- **Ramp down**: virtual users decrease back to 0 over 10 seconds.
Each virtual user runs the test function in a loop, sending HTTP requests and pausing 1 second between iterations to simulate realistic usage.
 
Results are evaluated against **thresholds**. If a threshold is crossed, the test exits with an error code. A `✓` means the threshold passed, a `✗` means the system did not meet the expected performance target.
 
## Installing k6
 
### macOS
```bash
brew install k6
```
 
### Linux (Debian/Ubuntu)
```bash
sudo gpg --no-default-keyring \
  --keyring /usr/share/keyrings/k6-archive-keyring.gpg \
  --keyserver hkp://keyserver.ubuntu.com:80 \
  --recv-keys C5AD17C747E3415A3642D57D77C6C491D6AC1D69
echo "deb [signed-by=/usr/share/keyrings/k6-archive-keyring.gpg] \
  https://dl.k6.io/deb stable main" \
  | sudo tee /etc/apt/sources.list.d/k6.list
sudo apt-get update && sudo apt-get install k6
```
 
### Windows
```powershell
winget install k6 --source winget
```
 
After installation, close and reopen your terminal, then verify:
```powershell
k6 version
```
 
> **Note for Windows users**: if `k6` is not recognised after installation, add it to your PATH manually:
> ```powershell
> $env:PATH += ";C:\Program Files\k6"
> ```
> To make it permanent:
> ```powershell
> [System.Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";C:\Program Files\k6", "User")
> ```
> Then close and reopen the terminal.
 
## Running the Tests
 
The tests run against the deployed server. No local setup is required.
 
### Windows - run all tests at once
```powershell
.\tests\load\run_load_tests.ps1
```
 
With a custom URL:
```powershell
.\tests\load\run_load_tests.ps1 -BaseUrl https://yovi.13.63.89.84.sslip.io/api
```
 
### Linux / Mac - run all tests at once
```bash
chmod +x tests/load/run_load_tests.sh
./tests/load/run_load_tests.sh https://yovi.13.63.89.84.sslip.io/api
```
 
### Run a single test manually
```bash
k6 run -e BASE_URL=https://yovi.13.63.89.84.sslip.io/api tests/load/register.js
k6 run -e BASE_URL=https://yovi.13.63.89.84.sslip.io/api tests/load/login.js
k6 run -e BASE_URL=https://yovi.13.63.89.84.sslip.io/api tests/load/start_game.js
```
 
## Output Files
 
After each run, two files are saved per test inside `tests/load/results/`:
 
| File | Contents |
|---|---|
| `register_20260424_120000.json` | Raw metrics stream — every HTTP request with its timing, status code, and metadata |
| `register_20260424_120000.txt` | The console summary printed by k6, saved to disk |
 
The `results/` folder is git-ignored and should not be committed.
 
## Reading the Console Output
 
| Field | What it means |
|---|---|
| `http_req_failed` | Percentage of requests that received an HTTP error |
| `http_req_duration p(95)` | 95% of requests finished within this time |
| `checks_succeeded` | Percentage of assertions that passed |
| `vus` | Number of virtual users active at peak |
 
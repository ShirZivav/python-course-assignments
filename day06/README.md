
# Day 06 – Neuron Activity Simulator and Quantitative Analysis

## Project Description

This project extends my previous Neuron Activity Simulator using the Leaky Integrate-and-Fire (LIF) model.

The application simulates how neurons respond to electrical stimulation and allows users to explore three neuronal activity patterns:

- **Burst:** Multiple spikes occurring in short bursts.
- **Periodic:** Spikes occurring approximately every four seconds.
- **Inhibited:** Reduced neuronal activity due to inhibitory stimulation.

The Flask web application displays membrane potential graphs, spike times, and quantitative measures of neuronal activity.

---

## Project Development

- **Day 03:** Developed the original Python neuron simulator and Matplotlib animation.
- **Day 04:** Converted the simulator into an interactive Flask web application.
- **Day 05:** Added eight automated tests using pytest.
- **Day 06:** Extended the application with quantitative neuronal activity analysis and five additional automated tests.

The previous assignment folders remain unchanged.

---

## New Feature – Neuronal Activity Statistics

The new `calculate_statistics()` function in `main.py` calculates quantitative measures from the simulation results.

| Measure | Description | Unit |
|---|---|---|
| Spike count | Total number of detected spikes | Spikes |
| Simulation duration | Total duration of the simulation | Seconds |
| Firing rate | Average number of spikes per second | Hz |
| Mean membrane voltage | Average recorded membrane potential | mV |
| Mean interspike interval (ISI) | Average time between consecutive spikes | ms |

The firing rate is calculated by dividing the total number of spikes by the simulation duration in seconds.

The mean membrane voltage is calculated using all recorded voltage values, including voltage reset values.

The mean interspike interval is calculated by averaging the time differences between consecutive spikes.

When fewer than two spikes occur, the mean ISI is undefined and is displayed as N/A.

The new statistics are displayed in the web application and are recalculated whenever the user selects a stimulus pattern and runs the simulation.

---

## Example Results – Burst Neuron

The following results were obtained when running the Burst simulation:

| Measure | Result |
|---|---|
| Number of spikes | 24 |
| Simulation duration | 16.0 s |
| Firing rate | 1.50 Hz |
| Mean membrane voltage | -69.63 mV |
| Mean interspike interval | 613.91 ms |

These statistics provide a quantitative description of neuronal activity in addition to the visual representation of membrane potential.

---

## Project Files

- `main.py` – Neuron simulation, animation, and statistical calculations.
- `app.py` – Flask web application.
- `templates/index.html` – Web interface, statistics display, and scientific explanations.
- `static/style.css` – Website styling.
- `test_main.py` – Automated tests for simulation logic and statistics.
- `stimuli_burst.csv` – Burst stimulus data.
- `stimuli_periodic_4s.csv` – Periodic stimulus data.
- `stimuli_inhibited.csv` – Inhibitory stimulus data.
- `requirements.txt` – Python dependencies.

---

## Technologies Used

- Python
- Flask
- Matplotlib
- pytest
- HTML and CSS
- SVG illustrations
- CSV files

---

## Installation

Open a terminal inside the `day06` directory.

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

The project was tested using Python 3.14.0.

---

## Running the Web Application

Run:

```bash
python app.py
```

Open http://127.0.0.1:5000 in your browser.

Select Burst, Periodic, or Inhibited and click **Run Simulation**.

The application displays the membrane potential graph, spike count, simulation duration, firing rate, mean membrane voltage, mean ISI, and the first detected spike times.

The website also includes educational explanations and schematic illustrations of the three neuronal activity patterns, as well as an explanation of the firing threshold and voltage reset in the LIF model.

---

## Running the Original Simulator

Run:

```bash
python main.py
```

The original Matplotlib animation will open.

---

## Automated Testing

The eight automated tests from Day 05 were preserved, and five additional tests were added for the new statistical analysis.

### Day 05 Tests

- Loading stimulus data from a CSV file.
- Resting membrane voltage stability.
- Response to positive current.
- Response to negative current.
- Voltage leak toward the resting potential.
- Absence of spikes without stimulation.
- Spike generation and voltage reset.
- Correct simulation output lengths and time steps.

### Day 06 Tests

| Test | Description |
|---|---|
| `test_firing_rate` | Verifies firing rate, spike count, and simulation duration |
| `test_mean_voltage` | Verifies mean membrane voltage |
| `test_mean_isi` | Verifies mean interspike interval |
| `test_statistics_without_spikes` | Verifies behavior when no spikes occur |
| `test_statistics_single_spike` | Verifies behavior when only one spike occurs |

### Running the Tests

```bash
python -m pytest test_main.py -v
```

### Test Results

- Total tests: 13
- Passed: 13
- Failed: 0
- Success rate: 100%
- Initial execution time: 0.67 seconds
- Execution time after peer feedback improvements: 0.62 seconds
- Python version: 3.14.0
- pytest version: 9.2.0

All original and newly added automated tests passed successfully, both before and after the improvements following peer feedback.

---

## Day 06 – Peer Review

As part of this assignment, I cloned and reviewed two other students' repositories.

### Alon Pekerman

I followed the installation instructions but encountered a dependency installation error involving pandas on Python 3.14. I opened an issue requesting clarification regarding the recommended Python version.

**Issue:** [Dependency installation fails on Python 3.14](https://github.com/alonp1206/wis-python-course-2026-10-alon-pekerman/issues/1)

### Nimrod Ushnik

I manually installed the required dependencies, successfully ran the Flask application, generated a lick raster plot using the provided MATLAB data, and verified that all four automated tests passed.

I opened an issue suggesting the addition of a `requirements.txt` file and installation and execution instructions.

**Issue:** [Missing requirements.txt and setup instructions](https://github.com/nimrodushnik/Assignments/issues/1)

---

## Improvements Following Peer Feedback

Following feedback received from a fellow student on GitHub, the website was extended with additional educational content.

The student raised two main points:

- Why the membrane voltage does not visibly cross the firing threshold in the graph, even though spike events are marked.
- The suggestion to provide more scientific explanations of the different stimulus patterns in a fun and accessible way.

In response to this feedback, the following improvements were implemented:

- A scientific explanation of why the membrane voltage does not visibly cross the firing threshold in the LIF model.
- An explanation of the immediate voltage reset and the yellow markers representing spike events.
- Three educational cards explaining the Burst, Periodic, and Inhibited activity patterns.
- Color-coded schematic illustrations and simple analogies to make the scientific concepts more accessible.
- Responsive styling for different screen sizes.

### Understanding the Firing Threshold

In a biological neuron, an action potential rises above the firing threshold before the membrane potential decreases again.

However, this simulator uses the simplified Leaky Integrate-and-Fire model.

When the membrane potential reaches or exceeds the firing threshold of -55 mV, a spike is recorded and the voltage is immediately reset to -70 mV.

Because the voltage is saved after the reset, the threshold crossing itself is not visible in the voltage trace.

The yellow dots represent firing events rather than the full biological action potential waveform.

### Educational Activity Pattern Cards

The website now includes three educational cards:

- **Burst:** A neuron sending several messages in rapid succession, followed by a quiet period.
- **Periodic:** A neuron acting like a metronome, sending signals at regular intervals.
- **Inhibited:** Inhibitory stimulation acting like brakes on neuronal activity, reducing the likelihood of reaching the firing threshold.

Each card includes a color-coded schematic illustration and a scientific explanation.

The illustrations are conceptual examples and do not represent actual simulation results.

The underlying simulation and statistical calculations were not modified.

### Peer Feedback and Discussion

[GitHub Issue #1 – Feedback and discussion](https://github.com/ShirZivav/python-course-assignments/issues/1)

### Implementation of Peer Feedback

[Commit implementing the educational improvements](https://github.com/ShirZivav/python-course-assignments/commit/25a508e398fe3dbd72baee59ae885d0fefe3d311)

---

## AI Assistance

ChatGPT was used throughout the development of this project to assist with the original neuron simulation, Flask integration, automated testing, troubleshooting, and documentation.

During Day 06, ChatGPT assisted with:

- Reviewing other students' repositories.
- Identifying dependency installation and documentation issues.
- Drafting concise and constructive GitHub issues.
- Designing the new neuronal activity statistics feature.
- Implementing the `calculate_statistics()` function.
- Integrating the statistical results into the Flask web interface.
- Understanding the scientific meaning of firing rate, membrane voltage, and interspike intervals.
- Designing additional automated tests.
- Preparing project documentation.

The code was implemented locally in VS Code. The web application was executed locally, the Burst simulation results were inspected, and all 13 automated tests were run successfully.

### AI Assistance Following Peer Feedback

ChatGPT assisted in interpreting the peer feedback, explaining the scientific principles, drafting responses to the student, and implementing the educational HTML and CSS components.

The new educational cards were checked in the browser, and all 13 automated tests were executed successfully after the changes.

**Test result: 13 passed in 0.62 seconds.**

---

## Conclusion

This project demonstrates how a scientific Python simulation can be extended into an interactive web application with quantitative neuronal activity analysis.

The new statistical measures provide additional insight into neuronal firing patterns while preserving the original simulation model. Automated testing helps ensure the reliability of the simulation and statistical calculations.

The educational improvements implemented following peer feedback make the application more accessible and help users understand the scientific principles behind neuronal activity.

This assignment also provided an opportunity to practice collaborative software development through peer review, constructive feedback, GitHub issues, and iterative project improvement.

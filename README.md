# STM-scale-RTOS
Simplified version of STM-scale project with RTOS utilization.


## Design decisions
I chose to refactor my midterm project as it handled multiple ___ with different timing requirements that a RTOS approach resolves nicely.


# STM Scale: Bare-Metal to FreeRTOS
Connor Honag

## Demo Video & Code
* **Demo Video:** <!-- TODO: Insert video link -->
* **GitHub Repository:** <!-- TODO: Insert GitHub link -->

---

## Project Choice
For this mini-project, I chose to refactor our STM-based Scale midterm into a FreeRTOS-based project. I chose to limit the scope to a single board as I only had ready access to a single microcontroller, and I wanted to focus mainly on RTOS implementaion, as opposed to the logistics of borrowing another device. I made sure to retain the following aspects of the project to further my understanding of how RTOS works with each:
* **Data Acquisition & Processing:** 5 kHz hardware-triggered ADC sampling into a 16-sample circular DMA buffer, processed in 8-sample halves (625 Hz), along with an asynchronous EXTI interrupt for the local tare button (`PC13`).
* **UART Telemetry:** Periodic 100 Hz CSV formatting and transmission over `USART2` for live visualization on a laptop.
* **Physical Display:** Periodic 2 Hz I2C updates to the 7-segment display (`I2C1`).

In the original bare-metal design, coordinating these rates required dedicated software-flag timers (`TIM2` and `TIM3`), volatile flags polled inside `while(1)`, and the avoidance of blocking peripherals to mitigate conflicts. Refactoring this system with FreeRTOS allows each subsystem to run in its own task with deterministic timing without interfering with other tasks.

---

## Architecture Diagram
<!-- TODO: Insert RTOS architecture diagram showing ISRs (ADC1 DMA, PC13 EXTI), tasks (processTask, uartTask, displayTask), RTOS mechanisms (Thread Flags, scaleDataMutex), and data flow. -->

---

## Design Decisions
I decided to migrate processing of data, sending data over UART to the external computer, and displaying the reading on the 7-segment display as they are all tasks that require relatively high CPU overhead and could operate as blocking, and three seemed a sufficiently high number to begin understanding RTOS. I decided against migrating the DMA writes from the sensor as the direct-memory-access allowed for circumventing the CPU resource. I also decided to keep the tare button as an EXTI call as the related task required an immediate, short response, which felt better as a dedicated interrupt instead of what I perceive as a more involved task.

The assigned priority of each task was chosen as such: processTask is working with live data and is a bottleneck for the later steps, thus requiring a higher priority. uartTask is displaying that live data longitudinally, which behooves frequent and consistent data updates, securing a middling priority. displayTask is only updating occasionally anyway, with the human-readable requirement not being affected by a few milliseconds either way so it has the lowest priority.

To support my learning goal of focusing on RTOS, I decided not to modify the python visualization code to work on a singular board. As such, that visual has an extraneous "Scale B" reading, as it was designed to work with at least two scales. As this is merely a visual "bug" and not related to performance, I decided this was an acceptable loss.

---

## Consequence of RTOS
Moving the STM Scale from a bare-metal superloop to FreeRTOS introduced several notable behavioral and architectural changes, addressing limitations of the original design while adding new system-level tradeoffs.

### Improvements Over Bare-Metal
- As part of the original project I took extra time to utilize the non-blocking version of I2C communication that can be used with HAL. Had I originally done this project using an RTOS, a blocking I2C communication approach would have been notably easier to setup and sufficiently handled passed as a task to the RTOS system.
- The logic for tasks are now more readable, with the RTOS task paradigm isolating the code for each task as opposed to sorting through the main while loop or the specific EXTI callback.

### Limitations Compared to Bare-Metal
- There is significant memory-cost associated with the RTOS approach. As FreeRTOS needs space to save the state of each task and its own internal overhead to orchestrate the tasks.
- Greater familiarity with CubeMX is required to actually implement FreeRTOS. One could also manually type in everything, but that is a significantly greater overhead
- Sharing live sensor readings across asynchronous tasks introduces the risk of torn reads and race conditions. Protecting the struct with a mutex guarantees faster snapshots for UART and display updates, at the cost of additional overhead and the need to carefully manage flag clearing (such as latching and clearing the tare-applied bit once UART transmits it).

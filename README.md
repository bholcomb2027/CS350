# CS350
Project Reflection
Project summary
I built a Raspberry Pi thermostat prototype that reads room temperature from an AHT20 sensor over I²C. It uses a three-state machine—off, heat, and cool—and buttons to change modes and adjust the temperature set point. LEDs indicate heating or cooling behavior, while a 16×2 LCD displays the date, time, temperature, and thermostat settings. The program also sends a comma-delimited status record over UART to simulate sending data to a server. The project demonstrates how hardware and software can work together to control a system in response to sensor readings and user input.

What I did particularly well
I broke the program into smaller functions and used a state machine to organize the thermostat’s modes. I also connected the button callbacks to specific actions, which made the controls easier to follow. During testing, I checked the hardware behavior and worked through issues such as the LCD’s line formatting.

Where I could improve
I could improve the project by testing each peripheral and state transition more systematically, then documenting the results. I would also make error handling more robust—for example, handling a sensor or serial connection problem—and review timing and display updates to ensure they remain consistent during operation.

Tools and resources I’m adding to my support network
I used the Raspberry Pi, Python, GPIO Zero, the AHT20 sensor library, the LCD library, and the state-machine and serial libraries. I’ll also keep the lab guide, component documentation, error messages, and small test scripts as references for future hardware projects.

Transferable skills
This project helped me practice Python programming, event-driven button handling, state-machine design, sensor communication over I²C, GPIO control, serial communication, and integrating multiple hardware components. The debugging and testing process will also be useful in future programming and embedded-systems projects.

Maintainability, readability, and adaptability
I organized the functionality into methods for changing modes, adjusting the set point, updating the LEDs, preparing UART output, and managing the display. Comments explain the purpose of the hardware and program sections. Separating these tasks makes it easier to troubleshoot one feature or modify it later—for example, changing the display format or adapting the prototype for a cloud connection.

# CS-350: Emerging Systems Architectures and Technologies

**Charles Roaf**  
**Southern New Hampshire University**  
**Bachelor of Science in Computer Science**  
**Concentration: Software Engineering**

## About This Repository

This repository contains two projects I completed during CS-350: Emerging Systems Architectures and Technologies at Southern New Hampshire University. These projects demonstrate my understanding of embedded systems, Python programming, hardware-software integration, and the importance of considering hardware architecture when developing software applications.

Throughout this course, I gained valuable experience working with a Raspberry Pi, controlling hardware components through software, and understanding how different technologies communicate with one another. As someone pursuing a bachelor's degree in computer science with a concentration in software engineering, I found this course particularly interesting because it allowed me to see how programming concepts apply to physical systems.

The two projects I selected for my portfolio are my Morse Code with Button Input project and my Smart Thermostat final project. I believe these projects best demonstrate my problem-solving abilities, attention to detail, and willingness to learn new technologies.

---

## Project One: Morse Code With Button Input

### Project Summary

For this project, I developed a Python application that used a Raspberry Pi to transmit Morse code through two LEDs. The system included a red LED, a blue LED, a push button, and a 16x2 LCD display.

The red LED represented dots, while the blue LED represented dashes. I implemented a state machine to control the LED sequences and maintain the timing necessary for Morse code transmission.

The application allowed users to switch between transmitting SOS and OK by pressing a button. The LCD displayed the message currently being transmitted, providing visual feedback about the system's operation.

One of the main challenges was ensuring that the system could respond to button inputs while continuing to transmit Morse code. To address this, I implemented the LED blinking process in a separate thread. This allowed the program to monitor button inputs without interrupting the current transmission.

The project demonstrated how software can control physical hardware while managing timing requirements and responding to user input.

### Skills Demonstrated

- Python programming
- Raspberry Pi development
- GPIO input and output
- State machine implementation
- Multithreading
- LED timing and control
- LCD integration
- Hardware troubleshooting
- Testing and debugging

---

## Project Two: Smart Thermostat

### Project Summary

For my final project, I developed a smart thermostat prototype using a Raspberry Pi 4B and Python.

The purpose of this project was to create a functional thermostat capable of monitoring room temperature, adjusting temperature settings, and controlling heating and cooling indicators.

I used an AHT20 temperature sensor connected through I2C communication to monitor the surrounding temperature. The system included three operating modes: off, heating, and cooling.

The thermostat had a default temperature setting of 72 degrees Fahrenheit, which could be adjusted using physical buttons.

I programmed a red LED to indicate heating activity and a blue LED to indicate cooling activity. The LEDs provided visual feedback depending on the current temperature and selected operating mode.

The LCD displayed information such as the current temperature, date and time, and thermostat settings.

I also implemented UART communication at 115200 baud to transmit the operating state, current temperature, and temperature set point approximately every 30 seconds.

In addition to developing the prototype, I evaluated different hardware architectures to determine which would be most appropriate for a future production thermostat.

I compared the Raspberry Pi 4B, Microchip PIC32MZ-W1, and NXP RW612 based on processing capabilities, memory, communication interfaces, wireless connectivity, and overall suitability for an embedded application.

After evaluating these options, I recommended the NXP RW612 for further production evaluation because of its embedded design, wireless connectivity, and security capabilities.

This project helped me better understand how hardware and software decisions affect system performance and how business requirements influence technology recommendations.

### Skills Demonstrated

- Python programming
- Raspberry Pi 4B development
- Temperature sensor integration
- GPIO programming
- I2C communication
- UART communication
- State machine implementation
- LCD integration
- Hardware architecture analysis
- Embedded system design
- Testing and debugging
- Technical evaluation and recommendations

---

# Project Reflection

## 1. Summarize the Projects and What Problems They Were Solving

The two projects I completed during this course focused on developing software that could interact with physical hardware components.

The Morse Code project addressed the challenge of controlling multiple hardware components while maintaining accurate timing and responding to user input. I needed to develop an application that could transmit messages through LEDs while allowing the user to change messages without interrupting the system's operation.

The Smart Thermostat project involved creating a system that could monitor temperature, respond to user settings, and simulate heating and cooling operations. It also required me to evaluate different hardware architectures and determine which would be most suitable for future development.

Both projects helped me understand that developing embedded systems involves more than simply writing functional code. It also requires considering hardware limitations, communication methods, timing requirements, and overall system reliability.

I believe these projects demonstrate how software engineering principles can be applied to solve real-world problems involving hardware and software integration.

## 2. What Did I Do Particularly Well?

I believe one of my greatest strengths throughout these projects was my ability to approach problems logically and work through challenges until I understood what was causing them.

I have always been confident in my ability to learn quickly and pay attention to details. These strengths were especially valuable when working with unfamiliar hardware components and troubleshooting issues involving both software and physical connections.

During the Morse Code project, I successfully integrated button inputs, LED outputs, and an LCD display while maintaining the timing requirements for Morse code transmission. I also used the LCD to help identify and troubleshoot a wiring issue.

For the Smart Thermostat project, I believe I did particularly well combining several different components into one functioning application. I was able to integrate temperature monitoring, button controls, LED indicators, LCD output, and serial communication.

I am also proud of the architecture evaluation portion of the final project. Rather than focusing only on whether the prototype worked, I had to consider how different hardware platforms would support future development and business requirements.

My professional experience as a Quality Projects Coordinator has taught me the importance of accuracy, organization, and identifying the root cause of problems. I believe those skills helped me approach these projects with a mindset focused on understanding the problem rather than simply finding a quick solution.

## 3. Where Could I Improve?

One area where I could improve is becoming more efficient when troubleshooting complex hardware and software interactions.

Although I am comfortable researching problems and working through different solutions, I recognize that developing a more structured debugging process could help me identify issues faster and reduce unnecessary trial and error.

I would also like to continue improving my understanding of multithreading, memory management, and hardware communication protocols. These are areas that I believe will become increasingly important as I work on more advanced software development projects.

Another area I want to improve is planning for future modifications during the initial design process. While I was able to meet the requirements of these projects, I recognize that additional planning and testing could make future applications easier to expand and maintain.

I have always believed that there is room for improvement in every skill, regardless of experience. I do not want to become comfortable with knowing only enough to complete a particular assignment. My goal is to continue learning and developing the skills necessary to become a successful software engineer.

## 4. What Tools and Resources Am I Adding to My Support Network?

Throughout this course, I gained experience with several tools and resources that I plan to continue using in future projects.

Python has become an important part of my programming experience because of its flexibility and ability to interact with hardware components.

Working with the Raspberry Pi also introduced me to additional possibilities for developing embedded systems and testing software in a physical environment.

I gained a better understanding of GPIO programming, I2C communication, UART communication, and the importance of reviewing technical documentation when working with unfamiliar hardware.

GitHub is another resource I plan to continue using because it allows me to organize my projects, maintain a record of my work, and demonstrate my technical abilities to potential employers.

I also recognize the value of official hardware documentation, programming references, technical forums, and developer communities when researching unfamiliar problems.

Some of the resources I plan to continue using include:

- GitHub for project organization and version control
- Python documentation for programming references
- Raspberry Pi documentation for hardware integration
- Technical documentation for sensors and communication protocols
- Stack Overflow and other developer communities for troubleshooting
- Development and debugging tools for testing application functionality

One of the most important things I have learned is that being a successful developer does not mean knowing every answer. It means knowing how to find reliable information, understand it, and apply it effectively.

## 5. What Skills From These Projects Will Be Transferable to Other Projects or Coursework?

I believe several skills I developed throughout this course will be valuable in my future coursework and professional career.

One of the most important skills is problem-solving. Both projects required me to understand how different components worked together and determine how to address issues when something did not function as expected.

I also gained experience using state machines to organize application behavior. I believe this concept will be useful in future software development projects because it provides a structured way to manage different operating conditions and transitions.

Another transferable skill is understanding how software interacts with hardware. Before this course, much of my programming experience focused on software functionality. These projects helped me understand how hardware limitations, communication protocols, and timing requirements can influence software design.

I also gained a greater appreciation for testing and verification. Rather than assuming a program works simply because it runs without errors, I understand the importance of confirming that it behaves correctly under different conditions.

My professional experience has already taught me the importance of attention to detail, organization, and continuous improvement. This course allowed me to apply those same principles in a technical environment.

I believe the combination of technical knowledge and problem-solving experience will help me as I continue pursuing my degree in software engineering.

## 6. How Did I Make These Projects Maintainable, Readable, and Adaptable?

When developing these projects, I focused on organizing the application logic in a way that made the functionality easier to understand and troubleshoot.

Using state machines was particularly helpful because it allowed me to separate different operating conditions and define how the application should respond to specific events.

For the Morse Code project, separating the LED transmission process into another thread helped keep the application responsive while managing the timing requirements. Returning the state machine to an off state between Morse code symbols also helped maintain consistent timing and made the behavior easier to troubleshoot.

For the Smart Thermostat project, organizing the application around its different operating modes helped establish how the system should respond to temperature changes and button inputs.

I believe that keeping related functionality organized, using descriptive variable and function names, and avoiding unnecessary complexity are important practices for developing maintainable software.

One improvement I would consider for future versions of these projects is separating hardware-specific functionality from the main application logic. This would make it easier to modify individual components without having to redesign the entire application.

I would also like to expand the documentation and testing procedures so that someone unfamiliar with the projects could understand how they work and make improvements more easily.

I recognize that writing code that works is only one part of software development. Writing code that can be understood, maintained, and improved over time is equally important.

---

# Technologies and Concepts

Throughout these projects, I gained experience with the following technologies and concepts:

- Python
- Raspberry Pi 4B
- Embedded Systems
- GPIO Programming
- State Machines
- Multithreading
- I2C Communication
- UART Communication
- Temperature Sensors
- LED Control
- LCD Displays
- Hardware-Software Integration
- System Architecture Evaluation
- Debugging and Troubleshooting
- Testing and Verification
- Software Maintainability

---

# Conclusion

Completing these projects gave me a greater appreciation for the relationship between software and hardware and helped me better understand the responsibilities involved in developing embedded systems.

The Morse Code project strengthened my understanding of hardware control, timing, state machines, and managing multiple operations within an application.

The Smart Thermostat project expanded on those concepts by requiring me to integrate multiple hardware components, implement communication protocols, and evaluate different system architectures based on technical and business requirements.

Together, these projects demonstrated that software engineering involves more than writing code. It requires planning, problem-solving, testing, evaluating design decisions, and considering how an application can be improved over time.

As I continue working toward my bachelor's degree in computer science with a concentration in software engineering, I want to build on these experiences and continue developing my technical abilities.

I am confident in my ability to learn quickly, and have a high attention to detail.

# What I Will Take From MTM 3.2 Into My Professional Next Steps

**Author:** Nicolas de Haan
**Group project:** magic-system-price-drop

## Introduction 

Through group work sessions, I learned more about the concepts of coupling and decoupling and why finding the right balance between them is important. For example, in our system, the web UI and the vending machine never communicate directly but instead exchange information through the MQTT broker. This helps us separate the different components without breaking the business logic when changes are made, such as updating the web UI without having to touch the machine code. However, I also learned that not everything should be fully decoupled, as some processes need direct and reliable communication. In this reflection, I will discuss when coupling is the right choice, why decoupling is useful, and how these concepts affect the reliability and flexibility of our system. In my next steps, I want to apply these lessons when designing and improving systems, especially by considering which functions must remain reliable even when the internet connection is lost.

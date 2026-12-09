# What I Will Take From MTM 3.2 Into My Professional Next Steps

**Nicolas de Haan** · Group project `magic-system-price-drop`

---

## Introduction

Group work on our system made coupling and decoupling concrete: the useful question is not which one is better, but where each one belongs.

The web UI and the vending machine never talk to each other directly. They exchange information through the MQTT broker. That separation keeps the business logic intact when one part changes — the web UI can be updated without touching the machine code.

Not every link should be that loose. Some processes need direct, reliable communication. This reflection looks at when coupling is the right choice, why decoupling helps, and how both affect the reliability and flexibility of the system.

What I want to carry forward is the habit of deciding, while designing, which functions must keep working even if the internet connection is lost.

## When coupling is the right choice

Although decoupling has many advantages, I also learned that it has some disadvantages. Messages sent asynchronously can arrive late, be received twice or not arrive at all. This made me realise that not every process should be decoupled. My main takeaway is that processes that can wait should be decoupled, while processes that need an immediate and correct response should stay closely connected.

One example from our project is buying the last cola from the vending machine. When a customer clicks Buy, a command is sent through MQTT to vending/m_01/command. The machine then checks whether cola_stock > 0, reduces the stock and dispenses the drink. I realised that these steps should happen inside the machine rather than relying on the web UI. Otherwise, two customers could try to buy the last cola at the same time. If both rely on old stock information from the UI, they might both believe a cola is available. This is called a race condition. Another problem is that MQTT QoS 1 can deliver a command more than once. Without something like a unique command ID to recognise repeated requests, the machine could dispense two drinks for one purchase. This is something I would pay more attention to when improving our system.

A similar situation would occur if we introduced real payments. The customer needs a confirmed answer about whether the payment was successful or failed. Therefore, a synchronous request-response approach, such as an HTTPS API, would be more suitable than relying only on publish/subscribe.

The same applies to safety functions such as battery protection and cooling. These must run inside the machine's local control loop and cannot depend on the MQTT broker or internet connection. Even when the system is offline, the machine must still be able to protect itself.

Overall, I learned that coupling is not always a bad thing; it depends on where and why it is used. In my next steps, I want to consider this balance more carefully when designing systems and deciding which operations need to work independently and which require immediate communication.

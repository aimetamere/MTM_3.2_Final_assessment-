# What I Will Take From MTM 3.2 Into My Professional Next Steps

**Nicolas de Haan** · Group project `magic-system-price-drop`

---

## Introduction

Group work on our system made coupling and decoupling concrete: the useful question is not which one is better, but where each one belongs.

The web UI and the vending machine never talk to each other directly. They exchange information through the MQTT broker. That separation keeps the business logic intact when one part changes, the web UI can be updated without touching the machine code.

Not every link should be that loose. Some processes need direct, reliable communication. This reflection looks at when coupling is the right choice, why decoupling helps, and how both affect the reliability and flexibility of the system.

What I want to carry forward is the habit of deciding, while designing, which functions must keep working even if the internet connection is lost.

## When coupling is the right choice

Although decoupling has many advantages, I also learned that it has some disadvantages. Messages sent asynchronously can arrive late, be received twice or not arrive at all. This made me realise that not every process should be decoupled. My main takeaway is that processes that can wait should be decoupled, while processes that need an immediate and correct response should stay closely connected.

One example from our project is buying the last cola from the vending machine. When a customer clicks Buy, a command is sent through MQTT to vending/m_01/command. The machine then checks whether cola_stock > 0, reduces the stock and dispenses the drink. I realised that these steps should happen inside the machine rather than relying on the web UI. Otherwise, two customers could try to buy the last cola at the same time. If both rely on old stock information from the UI, they might both believe a cola is available. This is called a race condition. Another problem is that MQTT QoS 1 can deliver a command more than once. Without something like a unique command ID to recognise repeated requests, the machine could dispense two drinks for one purchase. This is something I would pay more attention to when improving our system.

A similar situation would occur if we introduced real payments. The customer needs a confirmed answer about whether the payment was successful or failed. Therefore, a synchronous request-response approach, such as an HTTPS API, would be more suitable than relying only on publish/subscribe.

The same applies to safety functions such as battery protection and cooling. These must run inside the machine's local control loop and cannot depend on the MQTT broker or internet connection. Even when the system is offline, the machine must still be able to protect itself.

Overall, I learned that coupling is not always a bad thing; it depends on where and why it is used. In my next steps, I want to consider this balance more carefully when designing systems and deciding which operations need to work independently and which require immediate communication.

## From one machine to multiple machines

Another thing we had to start thinking about is how our system would change if we added more vending machines in different locations, for example a second machine in Munich. Each machine could publish its telemetry under its own MQTT topic, such as vending/m_02/telemetry, while the dashboard subscribes to vending/+/telemetry to receive information from all machines. However, adding another machine would still require new credentials and topic permissions. This reminded me of the Sungrow example from Session 1, where different user roles shared the same API and a security weakness allowed a customer account to gain admin access. In our case, we would need to make sure that the credentials for m_02 cannot publish commands to vending/m_01/command, because one machine should never be able to control another. I also learned from Session 5 that different features need different deployment approaches. For example, a database logger that continuously receives MQTT messages needs an always-on service with a persistent connection. However, generating a monthly report from the stored data could be handled by a pay-per-request function.

## What I will take with me

My next step is to keep building CalmZ, a web platform where a patient sends a request, a doctor reviews it and the prescription goes to the pharmacy the patient chooses. I built the frontend and another student owned the backend, so coupling decisions are part of my daily work.

Our frontend and backend do talk directly, over HTTP to the API. What they share with the MQTT vending-machine system is that each side depends only on the agreed contract, not on the other's internals. When the contract was slightly wrong, things broke. The API sent a credit's id as a number, my frontend only accepted text, and every credit after a pharmacy cancellation disappeared. The fix was one shared rule, not a redesign. So I will write the boundary down and check it against what the other side actually sends.

I will also ask, "can this be late, or must it be correct now?" The shop and landing page can change alone. Payment needs an immediate, confirmed answer, like the last cola, where the stock check and dispense must happen in one place. I will also decide early which functions must still work when the connection, or the other person, is not there.

Patient data is a different question: privacy, which session 1 defined as the appropriate flow of information. Which doctor or pharmacy may see which prescription is an authorization decision. Growing means a new pharmacy gets its own permissions and a check that it cannot act outside them, just as machine m_02 must not command m_01.

I would still like to learn contract testing, where automatic tests check that both sides keep to the agreed API format, so mismatches fail in testing instead of in front of users. For this we set up a Staging branch thats keeps these mismatches away from users. We try the new backend there before it goes live. It still takes a person to notice. That's why I would like to learn contract testing, so an automatic test checks that both sides still match the agreed format and a mismatch fails in the test run instead of on a page someone has to remember to open.
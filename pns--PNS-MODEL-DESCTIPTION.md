# Privacy Number Binding Models

## Model Descriptions

### AX Model

<img src="/images/pns-1.png" alt="AX privacy number call flow" title="AX model flow" width="600">

- **Call experience:** A private number X is bound to number A. Any user B can call X to reach A. The real numbers of A and B are hidden.
- **Constraints:** A cannot call X. X can be bound to only one number.
- **Binding limit:** 1.
- **Use cases:** Consulting, real estate agencies, and similar services.

### AXB Model

<img src="/images/pns-2.png" alt="AXB privacy number call flow" title="AXB model flow" width="600">

- **Call experience:** Private number X is bound to A and B. A can call X to reach B, and B can call X to reach A. Both real numbers are hidden.
- **Constraints:** X may be reused, but AX and BX combinations must be unique. For example, A1X1B1 and A2X1B2 may coexist, while A1X1B1 and A1X1B2 may not because A1X1 repeats.
- **Binding limit:** 3,000.
- **Use cases:** Ride hailing, short term rentals, food delivery, and online medical consultations.

### AXE Model

<img src="/images/pns-3.png" alt="AXE privacy number call flow" title="AXE model flow" width="600">

- **Call experience:** A is bound to private number X and extension E. Any B can dial X and enter E to reach A. Both real numbers are hidden.
- **Constraints:** A cannot call X. X may be reused, but XE must be unique.
- **Binding limit:** 3,000.
- **Use cases:** Delivery services, ecommerce, and food delivery.

### AXYB Model

<img src="/images/pns-4.png" alt="AXYB privacy number call flow" title="AXYB model flow" width="600">

- **Call experience:** A is bound to private number X, and B to private number Y. A calls X to reach B, with Y shown as the caller ID. B calls Y to reach A, with X shown as the caller ID. Both real numbers are hidden.
- **Constraints:** X and Y may be reused, but AX and BY must each be unique. A1X1Y1B1 and A2X1Y1B2 may coexist; A1X1Y1B1 and A1X1Y1B2 may not because A1X1 repeats.
- **Binding limit:** 3,000.
- **Deferred allocation:** Y may be assigned when A calls X. If allocation is deferred, B cannot call Y first to reach A.
- **Use cases:** Higher privacy requirements, including medical and legal consultations.

### AXEYB Model

<img src="/images/pns-5.png" alt="AXEYB privacy number call flow" title="AXEYB model flow" width="600">

- **Call experience:** A is bound to private number X and extension E; B is bound to private number Y. A dials X and enters E to reach B, with Y shown as caller ID. B dials Y to reach A, with X shown as caller ID. Both real numbers are hidden.
- **Constraints:** X and Y may be reused, but BY and XE must each be unique. A1X1E1Y1B1 and A2X1E2Y1B2 may coexist; A1X1E1Y1B1 and A2X1E1Y1B2 may not because X1E1 repeats.
- **Binding limit:** 3,000.
- **Deferred allocation:** Y may be assigned when A calls X. If allocation is deferred, B cannot call Y first to reach A.
- **Unknown caller:** A may be unknown when the binding is created. A is bound after dialing X and entering E correctly.
- **Use cases:** Higher privacy requirements, including medical and legal consultations.

### NXEYB Model

<img src="/images/pns-6.png" alt="NXEYB privacy number call flow" title="NXEYB model flow" width="600">

- **Call experience:** Initially, only XEB is bound. Any A can dial X and enter E. The system then allocates Y, connects B, shows Y as caller ID, and forms AXEYB. For example, A1 calls X and enters E; Y1 connects to B and creates A1XEY1B. B calls back using Y1; X connects to A1 and shows X as caller ID. If A2 calls X and enters E, Y2 connects to B and creates A2XEY2B; B can call Y2 to reach A2 with X shown as caller ID. Both real numbers are hidden.
- **Constraints:** XE and YB must each be unique.
- **Binding limit:** 3,000.
- **Deferred allocation:** Y can only be allocated on an incoming call, not when creating the binding.
- **Unknown caller:** A can only be bound by calling X.
- **Use cases:** Ecommerce, food delivery, and courier interactions between merchants and customers. An order can show X and E so multiple agents can contact the customer through the same XE; the customer can also call back.

### XYB Model

<img src="/images/pns-7.png" alt="XYB privacy number call flow" title="XYB model flow" width="600">

- **Call experience:** Initially, only XYB is bound. The first caller A who dials X is bound, forming AXYB. Y connects to B, with Y shown as caller ID. B calls Y to reach A, with X shown as caller ID. Both real numbers are hidden.
- **Constraints:** X may appear in only one XYB binding until a caller A dials X and turns it into AXYB; X may then appear in other XYB bindings. The optional `customerUserId` is the customer's unique user ID. The `customerUserId`/X combination and YB must each be unique.
- **Binding limit:** 3,000.
- **Deferred allocation:** Y may be allocated when a number calls X.
- **Unknown caller:** A is bound only on the first incoming call to X. For example, given an XYB binding, A1 calls X and the call succeeds, converting it to A1XYB. If A2 subsequently calls X, the system reports that the binding does not exist.
- **Use cases:** Ecommerce, food delivery, and courier services.

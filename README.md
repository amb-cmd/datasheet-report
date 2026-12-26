# L293D Motor Driver — Datasheet Report

---

## 1. Device Overview

The **L293D** is a quadruple half-H driver in a 16-pin package. The four half-bridge channels are paired internally to form two complete H-bridges, each controlled by a shared enable pin (`1,2EN` for the first bridge, `3,4EN` for the second). Each output stage uses a Darlington transistor pair for current sinking and a pseudo-Darlington pair for current sourcing. This architecture allows bidirectional current control through a load connected between the two outputs of a bridge.

For a DC motor connected between `1Y` and `2Y`, driving `1A` high and `2A` low produces rotation in one direction; reversing the inputs reverses the motor; pulling the enable pin low places both outputs in a high-impedance state, allowing the motor to coast. The datasheet provides a function table covering these operating states.

---

## 2. Key Electrical Parameters

| Parameter | L293D | Datasheet Location |
| :--- | :--- | :--- |
| Continuous output current | 600 mA per channel | Recommended operating conditions |
| Peak output current | 1.2 A per channel (non-repetitive) | Absolute maximum ratings |
| Supply voltage range | 4.5 V – 36 V | Recommended operating conditions |
| Logic supply | Independent input | Recommended operating conditions |
| Built-in clamp diodes | Yes | Functional description |
| Operating temperature | 0 °C – 70 °C | Recommended operating conditions |
| Output saturation voltage (0.6 A) | 1.4 V source / 1.2 V sink (1.8 V max) | Electrical characteristics |
| Clamp diode forward voltage (0.6 A) | 1.3 V typical | Electrical characteristics |
| Input high-level threshold (Vss ≤ 7 V) | 2.3 V minimum | Electrical characteristics |

Two parameters are particularly relevant to practical design. The output saturation voltage of **1.4 V source** and **1.2 V sink** at 0.6 A represents a significant voltage drop and is the primary source of heat generation under load. The built-in clamp diodes have a forward voltage of approximately **1.3 V** at 0.6 A; these diodes are present in the L293D but absent in the plain L293, which requires four external fast-recovery diodes. This distinction is the primary reason the L293D is preferred for small motor applications.

The four center pins of the 16-pin package (pins `4`, `5`, `12`, and `13`) are connected together and used for heatsinking. When the logic supply is at or below 7 V, the input high-level threshold is 2.3 V minimum, making the inputs TTL-compatible and suitable for direct connection to 5 V microcontrollers.

---

## 3. PWM Speed Control

The L293D does not generate PWM signals; it passes an externally supplied PWM signal to the load. Three configurations are commonly used.

### 3.1 Enable-Pin PWM

The direction inputs are held steady while the PWM signal is applied to `1,2EN` (or `3,4EN`). The duty cycle determines the fraction of time the bridge is driven, and the motor alternates between driven and coasting states. This is the simplest implementation, though the speed-versus-duty-cycle relationship is not highly linear because the motor freewheels during the off portion.

### 3.2 Input-Pin PWM (Sign-Magnitude)

One input receives the PWM signal while the other sets direction. With `2A` held low and a 75% duty cycle on `1A`, the motor receives +V_out for 75% of the period and 0 V for the remainder, producing an average of 0.75 V_out.

### 3.3 Locked Antiphase

The enable pin is held high and `1A` and `2A` are driven with complementary PWM signals. The motor switches rapidly between forward and reverse, yielding better speed linearity at the cost of higher switching losses.

### 3.4 PWM Frequency Considerations

Below approximately **1 kHz**, audible noise from the motor is noticeable. At high frequencies, the L293D's switching times — rise time approximately **100 ns**, fall time approximately **350 ns**, turn-on delay approximately **750 ns**, turn-off delay approximately **200 ns** — occupy a larger fraction of the PWM period, reducing effective duty cycle and increasing dissipation. Literature on the L293D reports speed droop above roughly **10 kHz** due to switching losses.

A practical range of **1 kHz to 10 kHz** balances control precision against thermal performance, with higher frequencies permissible if the thermal design accommodates the additional loss. The datasheet does not provide a derating curve for the 600 mA rating versus ambient temperature, so continuous current is typically kept below approximately **400 mA** in practice.

---

## 4. Typical Applications

The L293D is used to drive relays, solenoids, small DC motors, and bipolar stepper motors. The combination of two integrated H-bridges, built-in flyback diodes, and an independent logic supply makes it suitable for microcontroller-based systems requiring bidirectional control of small inductive loads without discrete bridge construction.

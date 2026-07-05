# DrinkWater — Hardware Roadmap (for Robert)

Hey Robert. This is your step-by-step guide for the hardware side of our smart water-bottle project.

I wrote this in plain English and tried to connect new electronics stuff to things you already do in mechanical design and 3D printing. Read it once top to bottom, then use it as a checklist.

---

## 1. What we are building (in one paragraph)

A small **coaster** that sits under a water bottle. Inside it is a **weight sensor**. When someone drinks, the bottle gets lighter, the coaster notices, and it sends the weight to a phone app over wireless. The app (my job) does the math to figure out how much water they drank and reminds them to drink more.

**Your job:** build the coaster — the electronics inside it and the printed case around it.
**My job:** the phone app and all the "how much did they drink" logic.

Think of it like this: your box just needs to answer one question over and over — **"How many grams is sitting on top of me right now?"** — and whisper that number to the phone. That's it. All the smart stuff happens in my app.

> ### You're already most of the way there
> Looking at your past projects, you've done more of this than you might realize:
> - Your **Arduino MacroPad** means you already know **microcontrollers, firmware, the Arduino IDE, soldering a matrix, and even fitting an OLED into a 3D-printed case**. That's the exact skill set this project needs.
> - Your **Custom Linux Camera Server** means "send data from my device to another screen" is nothing new to you.
> - **Python, GitHub, SolidWorks, soldering, GD&T** — all listed on your resume, all useful here.
>
> So this isn't a from-scratch electronics course. It's really **3 new pieces** bolted onto stuff you already do: (1) reading a weight sensor, (2) running on a battery, (3) sending over Bluetooth instead of USB. The rest is your home turf.

---

## 2. The parts list (what to buy)

You said you'll grab a kitchen scale or order from AliExpress. Here's exactly what we need. **Buy the kitchen-scale type, NOT the bathroom-scale type** — I'll explain why below.

| Part | What it does | Rough cost |
|---|---|---|
| **1 kg load cell** | The weight sensor. It bends a tiny amount under weight and turns that into an electrical signal. | $2–4 |
| **NAU7802 board** (preferred) or **HX711 board** | A tiny "amplifier" chip that reads the load cell and hands the number to the brain. NAU7802 is cleaner/less noisy. | $2–5 |
| **ESP32-C3** (dev board, e.g. "supermini") | The brain. A tiny computer with built-in Bluetooth. | $3–5 |
| **500 mAh LiPo battery** | Power, so it's not stuck to a USB cable. | $3–5 |
| **TP4056 charging board** | Lets us charge the LiPo safely over USB-C. | $1 |
| Jumper wires, mini breadboard, USB-C cable | For connecting everything before we make it permanent. | $5–10 |

> **Why kitchen scale, not bathroom scale:** A bathroom scale's sensor is built to measure a 100 kg person. Asking it to notice one sip of water (~30 grams) is like using a bathroom scale to weigh a paperclip — it can't feel a change that small. A kitchen scale's sensor is built for a 1–5 kg range, so it CAN feel small changes. Same idea as picking the right measuring tool for the tolerance you need.

---

## 3. How the pieces connect (the mental model)

Here's the whole system as a chain. Water pushes down → sensor feels it → amplifier reads it → brain gets the number → Bluetooth sends it to the phone.

```
[ Water bottle ]
       |  (weight pushes down)
       v
[ Load cell ]  --->  [ NAU7802 ]  --->  [ ESP32-C3 ]  ---Bluetooth--->  [ Phone app ]
  (bends a bit)      (reads signal)     (the brain)                      (my job)
```

You only build the left 3 boxes. The arrow to the phone is where your work and my work meet.

---

## 4. The roadmap — build it in stages

**Important rule: do ONE stage at a time. Get it fully working before moving on.** This is the same as your prototyping approach — validate one mechanism before adding the next. If something breaks, you'll always know it was the thing you just added.

Each stage below has:
- **Goal** — what "done" looks like
- **What to learn** — the new skill
- **Milestone** — the exact thing that proves it works

---

### Stage 0 — Get the ESP32 set up (30–60 min, easy for you)

**Goal:** Get the ESP32 running a program. You did this on the MacroPad — this is just the same routine with a different chip.

**What to learn:**
- In the **Arduino IDE you already use**, add the **ESP32 board package** (Boards Manager → search "esp32" → install). The ESP32 needs this one extra install step that your MacroPad's chip didn't.
- Plug it in over USB, pick the right board + port, upload the "Blink" example to confirm the toolchain talks to this chip.

Think of this as the "first layer print test" — quick confirmation the machine talks to you before real work starts.

**Milestone:** The board's light blinks and you can print "hello" to the serial monitor. (You'll breeze through this.)

**Where to learn:** Search **"Random Nerd Tutorials ESP32 getting started"** if you hit any board-setup snags.

---

### Stage 1 — Read a weight (1–2 weekends) ← MOST IMPORTANT STAGE

**Goal:** Put a bottle on the load cell and see the correct weight in grams on your screen.

> **New idea for you:** On the MacroPad, a key was just ON or OFF — a simple yes/no signal. A load cell is different: it gives a **smoothly changing number** that goes up and down with weight. That's the one genuinely new concept in this whole project. Everything else you've basically touched before.

**What to learn:**
- **Wiring the load cell to the NAU7802**, then the NAU7802 to the ESP32. It's only 4 wires each — power, ground, and two data wires (this is the "I2C" connection; just follow the diagram, you don't need to understand it deeply yet).
- Install the sensor's code **library** (a ready-made helper — like downloading a proven CAD part from a library instead of modeling it yourself).
- **Calibration.** This part you'll get instantly because it's a mechanical idea:
  1. With nothing on it, tell the code "this is zero" (**tare** — same as tare on any kitchen scale).
  2. Put a known weight on it (say, a 500 g object), and tell the code "this reading = 500 grams." Now it knows the scale factor.

Your mechanical instincts matter a lot here: the load cell must be mounted **firmly and flat**, with the weight pressing on the correct spot. A loose or twisted mount gives garbage numbers — same as a part that rattles in a fixture gives bad measurements.

**Milestone:** Put a full bottle on it → screen shows the right weight. Take a sip and put it back → the number drops by about the right amount.

**Where to learn:** Search **"NAU7802 Arduino tutorial"** or **"HX711 load cell Arduino tutorial"** (if you got the HX711 instead).

---

### Stage 2 — Cut the cord (1–2 weekends)

**Goal:** Run the coaster on a battery and have it last a long time.

**What to learn:**
- Connect the **LiPo battery** through the **TP4056 board** so it powers the ESP32 and can recharge over USB-C.
- **Deep sleep.** This is a power-saving trick: instead of running non-stop and draining the battery, the brain "naps," wakes up every couple seconds, checks the weight, and goes back to sleep. Same spirit as turning off a machine between jobs instead of idling it all day.

⚠️ **Heads up:** This is the most frustrating stage — power stuff has lots of "why won't it turn on" moments. That's normal. Go slow, double-check + and – (polarity), and don't short the battery.

**Milestone:** Unplug from the laptop. The coaster still works on battery, and you can recharge it by plugging in USB-C.

**Where to learn:** Search **"ESP32 TP4056 LiPo"** and **"ESP32 deep sleep tutorial."**

---

### Stage 3 — Talk to the phone (1 weekend — WE DO THIS TOGETHER)

**Goal:** The weight number leaves your coaster and shows up in my app.

**What to learn:**
- Set up the ESP32 as a **Bluetooth (BLE) sender**. There's a standard example sketch you copy and adjust. Your side is simple: just broadcast one number — the current weight. (Think of your Linux camera server sending a video feed to a browser — same idea, but here you're sending one tiny number over Bluetooth instead of USB.)
- **Do this stage on a call with me.** I'll have the app ready to receive. We debug both ends at the same time so we know which side any problem is on.

Keep your firmware "dumb" on purpose: it should ONLY send the weight. All the "did they drink or refill?" thinking happens in my app. This keeps your job small and clean, and lets me change the logic without you re-flashing the hardware.

**Milestone:** You put a bottle on your coaster, and the number shows up live on my phone app.

**Where to learn:** Search **"ESP32 BLE peripheral Arduino example."** (But mostly, just ping me — this is our meeting point.)

---

### Stage 4 — Your victory lap: the real case (this is YOUR strength)

**Goal:** Turn the messy breadboard into a clean, printed coaster.

This is where you shine — it's basically a mechanical design project, your home turf. You already did exactly this on the MacroPad (3D-printed case with cutouts for the electronics), so this is a scaled-up version of something you've shipped. Design the coaster in **SolidWorks** with:
- A **pocket/fixture for the load cell** so it's held flat and firm, with the weight pressing on the right spot (mounting quality directly affects accuracy — you already know this).
- A **bay for the battery** and room for the boards.
- A **USB-C port cutout** for charging.
- A **non-slip base** and a flat top surface for the bottle.
- Clean **wire routing** so nothing rattles or pinches.

FDM print it, iterate on the fit like any of your prototypes. If you want to flex, your **nTop / lattice** skills could make it lightweight and good-looking.

**Milestone:** Everything lives inside a printed coaster. No loose wires. It looks like a real product.

---

### Stage 5 — Optional, for later: a real circuit board

Only if you want to level up after v1 works. Learn **KiCad** or **EasyEDA** (free PCB design tools) to turn the breadboard into a proper custom board. Great for your résumé, but **skip it for now** — a breadboard/protoboard version is perfectly fine for our first working prototype.

---

## 5. What to focus on vs. not worry about

**Focus your energy here (the new skills):**
1. Reading a weight (Stage 1) — the heart of the whole thing.
2. Battery + deep sleep (Stage 2) — the trickiest new part.
3. The Bluetooth handoff (Stage 3) — but we do that together.

**Don't over-think these yet (v2 stuff):**
- OLED screen on the coaster — you already put one on your MacroPad, so it's an easy add for you *later*. But it's not needed to prove the core idea works, so leave it out of v1.
- Wireless charging — cool, but adds cost and headaches. USB-C charging is fine for now.
- Custom PCB — later.

Rule of thumb: **get the ugly breadboard version working end-to-end FIRST.** A working ugly prototype beats a beautiful half-finished one. Once the whole chain works, then make it pretty (that's your Stage 4 strength).

---

## 6. Realistic timeline

Part-time, evenings and weekends:

| Milestone | Rough time |
|---|---|
| "It works on my desk" (weight → my phone shows it) | ~3–4 weekends |
| A prototype we'd proudly demo (in a printed case, on battery) | ~2–3 months |

The two things that always take longer than expected: **the battery/power stage** and **the Bluetooth connection**. Everything else is faster than you'd think. Don't get discouraged at Stage 2 — everyone hits walls there.

---

## 7. Your first move this week

1. Order the parts from Section 2 (kitchen-scale-type load cell, NAU7802, ESP32-C3, LiPo, TP4056, breadboard + wires).
2. While they ship, knock out **Stage 0** (add the ESP32 board package to your Arduino IDE) — 30 minutes, and you're already set up.
3. Message me once Stage 1 reads a weight — that's the moment we know this project is real.

Let's build it. 🚰

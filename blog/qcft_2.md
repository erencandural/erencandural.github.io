---
layout: default
title: QCFT There's a PCB Now
---

[Home](/) | [Blog](/blog) | [Projects](/projects) | [Resume](/resume)

# QCFT: There's a PCB Now

(First published 28/12/2026, last edited on 28/12/2026)
![Holding the PCB](/pictures/PCB.jpg)

Some months have passed since I updated the Queer Coded Fortune Teller. In this time period I've worked mainly on designing a PCB for the project.
Even though I've dabbled with PCB design here and there in the past, I had never had something manufactured, and mostly stuck to realizing designs on protoboards for fear of getting absolutely everything wrong and wasting time, money and components.
At the beginning of the design process of this project, I started with what I knew: a DC barrel jack, buck conversion and suitable headers for the RPi and the thermal printer.
I started designing a passable board around these ideas but then things got too messy for a product I wanted as a part of my portfolio and something I would want to present as finished.
As I grew more and more frustrated with component selection on LCSC, the modules I bought off AliExpress and just the overall lack of polish and order, I decided to start from scratch.
Since I'm not an electrical engineer by training, I decided to use Claude to help me figure things out. I wanted to tackle parts of the project one at a time, learn circuit design and best practices and take my time learning.

## Requirement Definition

When starting from scratch, I had several requirements.

- I should be able to design everywhere.

I'm doing this project on top of my daily job, as a learning experience. I work as an external consultant so I can't be bringing my personal computer to the client's office nor do I want to carry multiple computers. Therefore, even though I love and support KiCAD, I chose to use EasyEDA Std Edition from the browser, which also meant I could look up parts directly from LCSC easily.

- The board must be powered by USB-C Power Delivery.

As I mentioned, my circuit "design" capabilities in my bachelor's degree years were limited to soldering components onto protoboards and linking modules together. In these types of applications, the use of DC barrel jacks was pretty common and I used to hate the unremarkable barrel jack with shoddy-looking power adaptors. I wanted something plug and play, something that can be kept on a bedside table. So one of my goals was to learn USB-C Power Delivery.

- There must be safety measures, much like in any other finished consumer product.

This meant input protection, like a resettable fuse and a reverse-polarity diode. I was pretty much a beginner in designing PCBs of this caliber, so it was also my first time learning about decoupling capacitors, which keep the supply stable. Admittedly, that's very beginner knowledge, but I can confidently say it's now part of my practice.

- No modules whatsoever, it must be a self-contained circuit.

Apart from the cables, everything should be self-contained. This means implementing my own buck conversion directly on the board. I realize now that perhaps prototyping with modules first would have been a safer approach, but honestly I just decided to wing it.

- I must use surface-mount components as much as possible if I'm going to make use of a PCBA service.

The main reason behind this is that if I'm already ordering PCBs, I might as well order the full PCBA service and I already know how to solder through-hole components. Moreover, from an economic and logistics point of view, I don't want to hold onto a bunch of components I may or may not use in the future, not to mention the extra shipping and handling costs for those components. Instead I decided to have everything made and assembled via JLCPCB, this way I didn't have to worry about tape reels of components, reflow ovens, messy flux syringes, and keeping stencils in my small Milano bedroom / home lab.

I learned down the line that this was a pretty solid strategy for me. I still want to add SMD soldering to my skills in the future, however.

## Schematic and Layout Design

After outlining the parts of the circuit, I started laying down components one by one. Thankfully, the ICs for power delivery and buck conversion came with comprehensive reference designs that made things much easier for me.

- I used CH224A for 9V PD negotiation, which was then converted down to 5V with TPS563201DDCR.
- I used through-hole headers for the Raspberry Pi and the LCD screen instead of soldering them onto the board because I wanted to be able to reuse them for future projects if I needed.
- Added test points (in the shape of sparkles!) between critical points, like where components are powered and conversion happens.

For the layout, I wanted to forego speed and efficiency. I wanted to take my time with it, not just to place components well but to doodle cute details. I designed the copper pours to be in the shape of a heart and a huge sparkle, made my test points in the shape of little sparkles and added a huge crystal ball in the middle of the board.

I'm always fascinated with how the silkscreen art complements the functional design and sometimes even is the main focus on a board. One of the most memorable examples for me is the Adafruit Grand Central M4 board, which is named after the New York Grand Central Terminal and has the celestial ceiling design in the Main Concourse.

## Finishing the Circuit Design and Manufacturing

![The finished setup](/pictures/QCFTwPCB.jpg)

After a lengthy and iterative component selection process, doing the layout and checking (and then double checking and then triple checking) for errors with Claude, I finally had my board manufactured with JLCPCB. This is where I learned that most of the cost came from shipping and handling, not the PCBA. After opting to have only the top-side components assembled and solder the bottom THT on my own, I placed my order and patiently waited for my boards. I was pretty much numb with anxiety in those days. All in all, I started designing the PCB in September 2026 and had the finished working circuit in my hand by October 2026.

When I finally plugged the board in for the first time, it negotiated 9V and every 5V rail measured exactly as it should. When I saw that the fortune teller was working, I was simply ecstatic. I can say that I was riding the high of having a board I designed in my hands for at least two weeks.
With that, I concluded the electronics part of the Queer Coded Fortune Teller project, and started designing the enclosure.

The video of the QCFT working with the designed PCB can be seen below:

<iframe width="560" height="315" 
  src="https://www.youtube.com/embed/HY_SGbyyyK4" 
  frameborder="0" 
  allowfullscreen>
</iframe>
> QCFT w PCB

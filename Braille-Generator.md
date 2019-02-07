# Pertinent Information
## Introduction:
Braille is a universal method for written communication, employed by visually impaired individuals. It is a system based on cells of six to eight dots each. A six dot cell is organized into a 3 x 2 array, which offers 64 combinations of unique patterns, and an eight dot cell is arranged in a 4 x 2 array, which offers 256 unique combinations to represent one alphabet or contraction of a word. The general size of a dot in the braille cell is of about 1-2mm with a distance of 2-4mm between adjacent dots; the standard may be determined by respective countries [2]. Fig. 1 shows braille cells and their dimensions.
Braille is usually read by sliding the index finger from left to right across a line of braille cells. The average reading speed is about 125 words per minute, but speeds up to 200 words per minute are common [3].
Since the invention of braille by Louis Braille by the nineteenth century, visually handicapped individuals have been able to access a wide variety of written material. However, in the present age, a lot of this information is available in electronic form, thus giving rise to the need of developing electronic braille generators. Electronic braille generators convert digital text into tactile braille.
This comparative analysis paper compares and contrasts the braille generators available. It draws a comparison between numerous actuating techniques: such as SMA wires, electromagnetic solenoids, pneumatic actuators, piezoelectric actuators, electrorheological fluid (ER Fluid) actuators, elastomers, and relays, among others. It also discusses the three categories of refreshable braille displays: linear braille, rotating braille and Panda braille. The focus of the study remains in consideration to the requirements of the general visually disabled population in developing countries.
![](https://fontmeme.com/images/Braille-Alphabet-550x466.png)
## The Existing Solutions:
### 1.Refreshable Braille Display
A braille display device operates by lowering and raising different combinations of pins electronically to produce in braille what appears on a portion of the computer screen. A braille display device connects to a standard computer with a special cable. It takes information appearing on the computer screen, translates it and displays it in braille, a line at a time. A line of refreshable braille consists of a series of electronically-driven pins that pop up to form braille characters. As the cursor on the screen moves across a line or down the page, the line of braille characters changes to reflect what is currently under or near the cursor. This ever-changing line of braille is called refreshable. Refreshable Braille is available on some portable Braille Note talking devices, or on a full 20, 40, or 80 character device that attaches in front of the keyboard on a standard computer. The refreshable braille display provides direct access to information, giving the student the ability to check format, spacing and spelling and is quiet in comparison to a braille writer or embosser.
![](http://www.flying-blind.com/images/238.jpg)
### 2.Braille Printer/Embosser

The braille embosser is a printer attached to a computer which is used to produce a braille copy of text. A braille embosser may also be attached to braille note taking devices for the same purpose. With the use of a braille embosser, a student is able to print a braille copy of his or her personal notes and written work. The embossers require heavy-weight paper and most models print on just one side. Interpoint printers emboss braille on both sides of the page, conserving paper, but are much more expensive. Smaller volume production embossers are less expensive than larger volume production models. In order to translate a computer file into a braille document, it is necessary to also purchase a braille translation program.
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSjpLBcWykEXq46mYC_ACyLc7BzAOp52kkrfOof2J8melXB-q1cvA)
### 3.Braille Translation Software
 

Braille translation software converts printed text into braille. Translated text may then be printed for the student using a braille embosser (braille printer). Commonly used products include Duxbury Braille Translator, MegaDots, and Braille 2000.
![](http://enabled.in/wp/wp-content/uploads/2015/03/duxbury-systems-dbt-braille-software.jpg)
### 4.Electronic Braille Note Takers
Electronic braille note taking devices, like this one from Freedom Scientific, may be used by a student to take notes in class using either a Braille or standard (QWERTY) keyboard. Those notes may then be transferred to a computer for storage, or printed in either braille or print formats. Many note taking devices have word processors, appointment calendars, calculators or clocks, and can do almost everything a computer can do. Some note taking devices have a speech program with braille input and some also feature a refreshable braille display. The note taking devices generally are the size of a book and are easily carried and used by the student. Note Takers are available from a wide range of distributors including those who specialize in products for people who are blind (and will be able to provide follow up customer service) as well as from Amazon
![](https://www.quantumrlv.com.au/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/e/l/elbrailleg2_small__1.png)
##  Components And Working Of Braille Generator:
Braille language
As per Wiki "Braille is a tactile writing system used by people who are blind or visually impaired. It is traditionally written with embossed paper. Braille-users can read computer screens and other electronic supports thanks to refreshable braille displays. They can write braille with the original slate and stylus or type it on a braille writer, such as a portable braille note-taker, or on a computer that prints with a braille embosser. The pattern for each alphabet for this language is shown in the image below."
### Components
1.	Solenoid Actuator – X6 nos
2.	Jumping wires
3.	Relay – X6 nos
4.	Arduino
Writing code
We are going to use the pin numbers 2,3,4,7,12,13. Each pin will be connected to the positive end of the solenoid actuator. The code which we are going to write now is based on the conceptual pattern of Braille language. Here, we will be using six pins and one ground pin. For every different pattern, we will be using a different format of the coding. Have a look at the image below to learn about the patterns of the language. Look at the pattern of the letter A. To make the pattern work out, you need to make pin 2 high and the rest of the pins, namely 3,4,7,12, and 13, LOW. I have shown the image of the pattern, naming and pin numbers for the pattern.
Have a look at the code given below. Just copy and paste the code in Arduino IDE to get the same output for the Braille concept. In the code given below, I have written only for three alphabets. You just alter the code for the rest of the alphabets and numbers.
1.	char data;  
2.	void setup() {  
3.	    pinMode(2, OUTPUT);  
4.	    pinMode(3, OUTPUT);  
5.	    pinMode(4, OUTPUT);  
6.	    pinMode(7, OUTPUT);  
7.	    pinMode(12, OUTPUT);  
8.	    pinMode(13, OUTPUT);  
9.	    Serial.begin(9600);  
10.	}  
11.	void loop() {  
12.	    data = Serial.read(); {  
13.	        //for letter A  
14.	        digitalWrite(2, HIGH);  
15.	        analogWrite(3, -255);  
16.	        digitalWrite(4, LOW);  
17.	        digitalWrite(7, LOW);  
18.	        digitalWrite(12, LOW);  
19.	        digitalWrite(13, LOW);  
20.	        delay(1000);  
21.	        digitalWrite(2, LOW);  
22.	        analogWrite(3, -255);  
23.	        digitalWrite(4, LOW);  
24.	        digitalWrite(7, LOW);  
25.	        digitalWrite(12, LOW);  
26.	        digitalWrite(13, LOW);  
27.	        //for letter b  
28.	        digitalWrite(2, HIGH);  
29.	        analogWrite(3, 255);  
30.	        digitalWrite(4, LOW);  
31.	        digitalWrite(7, LOW);  
32.	        digitalWrite(12, LOW);  
33.	        digitalWrite(13, LOW);  
34.	        delay(1000);  
35.	        digitalWrite(2, LOW);  
36.	        analogWrite(3, -255);  
37.	        digitalWrite(4, LOW);  
38.	        digitalWrite(7, LOW);  
39.	        digitalWrite(12, LOW);  
40.	        digitalWrite(13, LOW);  
41.	        //for letter c  
42.	        digitalWrite(2, HIGH);  
43.	        analogWrite(3, -255);  
44.	        digitalWrite(4, LOW);  
45.	        digitalWrite(7, HIGH);  
46.	        digitalWrite(12, LOW);  
47.	        digitalWrite(13, LOW);  
48.	        delay(1000);  
49.	        digitalWrite(2, LOW);  
50.	        analogWrite(3, -255);  
51.	        digitalWrite(4, LOW);  
52.	        digitalWrite(7, LOW);  
53.	        digitalWrite(12, LOW);  
54.	        digitalWrite(13, LOW);  
55.	        //the same way use all the 26 patterns and control the pins to get braille patterns for all the 26 letters.  
56.	    }  
57.	}  
### Connecting the Arduino
Now, it is time to connect your Arduino with the Solenoid Actuator with the help of the breadboard along with the relay. I will simply explain the concept of connecting Solenoid Actuator to Raspberry Pi without the relay. It is a must to connect the relay with Solenoid Actuator to get an efficient output. Connect the pins, as shown in the images given below.
![](https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/braille-language-using-arduino/Images/arduinooo.jpg)
## Concept Design
Important design criteria for refreshable braille displays is cost effectiveness, reliability, and low maintenance. This paper presents a concept design of a linear refreshable braille display that uses electro-cutaneous stimulations to induce the perception of braille characters on the fingertip. Such a device does not have any actuators, and therefore wear and the cost of maintenance is at a minimum. The proposed device is a hybrid of an EC based device [12] and a linear refreshable braille display [9]. The display consists of 8 cells comprising of 6 dots each, set linearly. Fig. 5 shows the architecture of the design. The circuit modulates pulsed inputs at the base of transistors; in turn, these transistors drive a combination of diodes, inductors, and capacitors to generate current spikes at the fingertip-the fingertip acts as the load. To prevent high currents from flowing through the body upon activation of multiple dots, the signals are generated out of sync. This asynchronization is sufficient to prevent accumulation of charge, yet subtle enough to be indistinguishable to the brain, thus simulating the feeling of a set braille cell. Furthermore, a safety circuit is included which shuts down the device in case of any malfunction.

Such a device was manufactured and tested on 20 able-bodied individuals. 18 of the 20 individuals were able to distinguish between the distinct dots of the braille cells.

The device demonstrated a turn-on delay time of 14ns and a turn-off delay time of 50ns [22]. It required only 12V to operate and the manufacturing cost of each dot was $0.80. Table 2 shows the comparison between electro-cutaneous stimulations and conventional actuating techniques.
![](https://ieeexplore.ieee.org/mediastore_new/IEEE/content/media/7592497/7606880/7606935/7606935-fig-5-source-small.gif)
## Bibliography:
[1] A Comparative analysis of Braille Generation Technologies;https://ieeexplore.ieee.org/document/7606935

[2] A Comparative analysis of Braille Generation;Technologies;https://www.researchgate.net/publication/309499976_A_comparative_analysis_of_Braille_generation_technologies

[3]Braille Generator And Converter;https://patents.google.com/patent/US20170084201A1/en

[4]Image:1.https://fontmeme.com/images/Braille-Alphabet-550x466.png

2.http://www.flying-blind.com/images/238.jpg

3.https://ww1.prweb.com/prfiles/2012/04/25/9734852/basic_v4_03_72dpi.jpg

4.http://enabled.in/wp/wp-content/uploads/2015/03/duxbury-systems-dbt-braille-software.jpg

5.https://www.quantumrlv.com.au/media/catalog/product/cache/1/image/9df78eab33525d08d6e5fb8d27136e95/e/l/elbrailleg2_small__1.png

6.https://ieeexplore.ieee.org/mediastore_new/IEEE/content/media/7592497/7606880/7606935/7606935-fig-5-source-small.gif

7.https://csharpcorner-mindcrackerinc.netdna-ssl.com/article/braille-language-using-arduino/Images/arduinooo.jpg































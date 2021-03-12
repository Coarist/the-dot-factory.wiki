The Dot Factory is posted by [eran.io](http://www.eran.io/the-dot-factory-an-lcd-font-and-image-generator/). 

The dot-matrix display module is also referred to as the "graphics display". Many microcontroller (MCU) projects would need a means more than a few LEDs to interact with their user. In such projects, the graphics display provides a man-machine interfacce that is both information-rich and easy-to-read. Their low cost and lower power consumption easily justify the improved sophistication in the end product. 

To drive a graphics display, arrays of byte are used to store graphic symbols such as character and icon. The individual bits in a byte represents a pixel state (on/off, light/dark). For example, capital letter 'A' in an 8-column 5-row pattern: 

`00011000  0x18`\
`00100100  0x24`\
`01111110  0x7E`\
`10000001  0x81`\
`10000001  0x81`

The developer could create these byte arrays by hand. It can become intensive work when the byte array gets large - for example, when Asian character sets are to be implemented or when many different character sizes are desired. 

The Dot Factory comes a handy tool for such scenario. When running the DTF Windows program, the developer select font, character size(s) and the subset(s) of character. TDF draws in the specified Windows font, then auto-magically generates the "C" structures and constant arrays in accordance with the developer's choice. The generated "C" code can be plugged into the programmer's code project. The programmer writes appropriate code to draw in the bit-pattern for each character that he/she desires, and output to the graphics display. The selected Windows typefaces are displayed on the target device. 

Likewise, The Dot Factory can also convert bitmap picture in a fashion similar to fonts (discussed above) which is very useful for icons or even pictures. TDF translates them into "C" byte arrays that the developer can implemented onto the target device. 

The structs and arrays mentioned above have been, so far, referred to narrowly as code entities in the "C" programming language. It would be useful to point out that the output of TDF is more general - suitable for both "C" and "C++". 
    


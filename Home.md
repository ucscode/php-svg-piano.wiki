# **PhpSvgPiano Documentation**  

PhpSvgPiano allows you to generate an SVG representation of a piano keyboard, with flexible customization options for key colors, text styles, and octave ranges. It is object-oriented, making it easy to manipulate and configure.

## **1. Introduction**  
- Overview of the library  
- Key features  
- Use Cases 

## **2. Getting Started**  
- Installation instructions (`composer require ucscode/php-svg-piano`)  
- Quickstart Example  
- Rendering the SVG output  

## **3. Patterns**   
- **KeyPattern**: Specifies fill, stroke, and other key properties  
- **TextPattern**: Controls font color, size, stroke, and positioning  
- **RenderPattern**: Defines appearance for pressed/released keys and text 

## **4. Configuration**  
- Overview of `Configuration` class  
- Components Of Configuration 
- How configuration works with Piano 
- Controlling text visibility 
- Example configurations  

## **5. Pitch**  
- Understanding `Pitch` class  
- Handling note names and octaves 
- Enharmonic equivalence 
- Example usage  

## **6. NoteParser**  
- Parsing single/multiple notes 
- Handling input formats (space/comma-separated notes)  
- Example conversions 

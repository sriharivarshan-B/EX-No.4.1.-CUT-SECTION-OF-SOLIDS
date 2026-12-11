# EX No.4.1. CUT SECTION OF SOLIDS

**DATE:** 2/11/26  
**NAME:** Sri Harivarshan B  
**REG. NO.:** 26018662

## AIM

To create the solid model from given drawing and section the solid model

## REQUIREMENTS:

1.  Autodesk Fusion 360
2.  Windows 10 3.16 GB of RAM (integrated graphics recommend 1 GB or more)
3.  2.5 Mbps or faster download; 500 Kbps or faster upload

## PROCEDURE:

### 1. Open Fusion 360 and study the drawing

Open Autodesk Fusion 360 and start a new design. Check that the units are set to mm. Before drawing anything, look at the given drawing and note the main sizes: a 10 mm thick base plate, a Ø50 round boss on top, two Ø12 holes at the ends, a Ø20 hole with a Ø30 counterbore (6 mm deep) and one small Ø6 hole on the side.

<img width="1500" height="845" alt="fig_01" src="https://github.com/user-attachments/assets/ca2c2d1c-3196-409b-814a-0e10a305c566" />

---

### 2. Draw the base sketch

Click Create Sketch and pick the top (XY) plane. Draw a Ø50 circle at the origin. Then draw a Ø30 circle with a Ø12 circle inside it, 35 mm to the left of the centre. Join the Ø30 and Ø50 circles with two tangent lines. Now use the Mirror tool, select these items, and pick the vertical axis as the mirror line to get the same shape on the right side.

<img width="1500" height="1125" alt="fig_02" src="https://github.com/user-attachments/assets/b1ad5210-66b7-4530-8ebe-9eb3c68cf155" />


### 3. Trim the extra lines

Use the Trim tool and click on the extra circle parts that fall inside the outline. You should be left with one closed outline, like a flange, with two Ø12 holes at the ends. Then click Finish Sketch.

<img width="1500" height="1125" alt="fig_03" src="https://github.com/user-attachments/assets/ff6e9f53-e441-4209-bfa9-a1a524896dfd" />


---

### 4. Extrude the base plate

Select the outline (the area between the outer edge and the two Ø12 holes) and use the Extrude command. Give a distance of 10 mm. The base plate is ready with its two holes.

<img width="1500" height="1125" alt="fig_04" src="https://github.com/user-attachments/assets/0d01ace9-0f48-4e2c-bfc8-221164eb7a13" />


### 5. Extrude the round boss

Start a new sketch on the top face of the plate and draw a Ø50 circle at the origin. Extrude it 28 mm upwards and set the operation to Join, so the boss and the plate become one solid. The total height is now 38 mm.

<img width="1500" height="1125" alt="fig_05" src="https://github.com/user-attachments/assets/9756b689-00eb-4faf-9c2c-f8ae6429475e" />


---

### 6. Cut the Ø20 hole

Draw a Ø20 circle at the centre of the top face. Use Extrude and change the operation to Cut. Give a big distance (65 mm here) so the hole goes all the way through the part.

<img width="1500" height="1125" alt="fig_06" src="https://github.com/user-attachments/assets/08b5e34c-03ac-49c1-b6e3-1c0ea9c8ff2b" />


### 7. Make the Ø30 counterbore

Draw a Ø30 circle on the top face with the same centre. Extrude it as a Cut with a depth of 6 mm. This makes the step (counterbore) at the top of the hole, as given in the drawing.

<img width="1500" height="1125" alt="fig_07" src="https://github.com/user-attachments/assets/93e4460a-6d1d-413e-9809-0f54ca953f52" />


---

### 8. Sketch the Ø6 side hole

Select the front face of the boss and start a new sketch on it. Draw a Ø6 circle on the centre line and dimension it 12 mm down from the top edge of the boss.

<img width="1500" height="1125" alt="fig_08" src="https://github.com/user-attachments/assets/f02ab2bd-ee11-4a4b-bb3f-fa57713aea4a" />


### 9. Cut the Ø6 hole

Finish the sketch and use Extrude with the Cut operation on the Ø6 circle. Make it go through the wall of the boss until it meets the Ø20 hole. The 3D solid model is now complete.

<img width="1500" height="1125" alt="fig_09" src="https://github.com/user-attachments/assets/e1862a06-21c3-4b3b-a139-612aca5eb335" />

---

### 10. Make the drawing sheet

Switch to a drawing from the finished design. Place the front view, side view, top view and an isometric view. Turn on the hidden lines, add the main dimensions (100, 38, Ø50, Ø30, Ø20, Ø12 and Ø6) and fill in the title block with the name and exercise number.

<img width="1500" height="1125" alt="fig_10" src="https://github.com/user-attachments/assets/419cb6ff-42f4-42e4-9755-c2392fae2546" />


---

## RESULT:

<img width="1328" height="1000" alt="fig_11" src="https://github.com/user-attachments/assets/780eb399-9277-44f6-b356-eaadfe299a2a" />


<img width="1500" height="1125" alt="fig_12" src="https://github.com/user-attachments/assets/c2f44e27-995c-4921-a5b5-7537efb3098a" />


**Thus, the cut section for solid model is created.**

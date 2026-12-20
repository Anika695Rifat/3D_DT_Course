# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** Anika Tahsin Rifat 
**Date:** 20.12.2026

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [X] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: Visualizing Existing Data 

**Result**

![Exercise A1: OBJ file transformed](figures/track-a/ex1_obj_file_transformed.png)

![Exercise A1: height modified](figures/track-a/ex1_height_modified.png)

![Exercise A1: loose part for flexibility](figures/track-a/ex1_loose_part_for_flexibility.png)

[Download the Blender output file](figures/track-a/ex1_visualizing_existing_data.blend)
**Reflection**

- **What did you do?**
  I prepared a height model of twente campus area with AHN elevation tile data. Then I imported it in Blender as terrain and used LOD2.2 in OBJ format. Then I transformed the building mesh to fit the terrain and use loose part to be able to edit single building in future. 
- **What did you struggle with, and how did you solve it?**
  Following the instruction and complete the task was easy.  
- **How useful is it for your own digital twin? Will you use it in your final?**
  The excercise is useful for my final assignment. I can use Blender to test tile for ground fiting. 
### Exercise A2: QGIS to Blender 

**Result**

![Exercise A2: water polygon added in QGIS](figures\track-a\ex2_water_poly_added.png) 

![Exercise A2: surrounding map used as reference](figures\track-a\ex2_surrounding_map.png)

![Exercise A2: reference image](figures\track-a\ex2_reference_image.png) 

![ output link for ex2 ] (figures\track-a\qgis_to_blender.qgz)

**Reflection**

- **What did you do?**
 In Qgis I built polygon for buildng and water > bufferd the water layer and calculated difference with building layer > saved the .shp file
 In Blender, cleaned the geometry with knife project > dissolve faces and edge tools. 
- **What did you struggle with, and how did you solve it?**
Understanding the edge and face was difficult but I solved it by using the statistics tool. 
- **How useful is it for your own digital twin? Will you use it in your final?**
  QGIS is most certainly important has already been used in assignment. With Blender as I approached deeper excercise, it seems helpful with geometry change or correction. 

### Exercise A3: OSM to Blender 

**Result**

![Exercise A3 result](figures\track-a\ex3_uv_edit.png) 
![Exercise A3 result](figures\track-a\ex3_face_extrusion.png)
![Exercise A3 result](figures\track-a\ex3_roof_window.png) 



**Reflection**

- **What did you do?**
  I modelled a building by extruding its footprint, adding loop cuts, and insetting faces to create a grid of windows as well as edited the UV layout, and exported the result as an FBX file.
- **What did you struggle with, and how did you solve it?**
 Several faces pointed the wrong way after extruding and cutting, so I had to clean up the face orientation. The window grid also needed many repeated inset steps. In UV editing it was taking  little bit more time than the others. 
- **How useful is it for your own digital twin? Will you use it in your final?**
This excercise helped me to see the difference of LOD 1 and 2.

### Exercise A4: _name of the exercise_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise A5: _name of the exercise_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)

_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

---


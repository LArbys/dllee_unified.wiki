### SelNueID.cxx Branches

The the 1e1p analysis code can be found [here](https://github.com/LArbys/LLCVProcessor/blob/develop/InterTool/Sel/NueID/SelNueID.cxx)


|  **Variable Name** | **Type/Value** | **Description** |
|  :------ | :------ | :------ |
|  run | 7146 | MicroBooNE run, subrun, event |
|  subrun | 64 |  |
|  event | 3219 |  |
|  vtxid |  | The vertex identification number. Starts at 0 |
|  vertex_x | 228.555 | Reconstructed vertex position (not corrected for space charge effect; i.e., an interaction just at the cathode would generally show up several centimeters in to the detector) |
|  vertex_y | 43.7043 |  |
|  vertex_z | 911.35 |  |
|  n_par | 2 | The number of particles reconstructed. These particles are at least matched across two planes. Each particle is represented by a straight line of thickness 3 pixels (1cm) |
|  par_score_v | (vector<float>*)0x3b03aa0 | This a vector which length number of reconstructed particles. It contains the IoU score for the matching across planes. The IoU score is called "intersection over union" and a image example is show in the other document. Also David's thesis section F.5. There should be no numbers less than 0.1 because that's the cutoff for "matching". You will see some numbers larger than 1, that is to encourage matching across 3 planes if possible. |
|  vtx_xing_U | 2 | Per plane we store the number of crossing points a 5 pixel circle makes with clustering coming out of the vertex. This can help remove vertices with tiny protons coming off which fail to match |
|  vtx_xing_V | 2 |  |
|  vtx_xing_Y | 2 |  |
|  vtx_charge_U | 1 | This requires that the vertex be located on charge, this is the same as the cell below |
|  vtx_charge_V | 1 |  |
|  vtx_charge_Y | 1 |  |
|  vtx_dead_U |  | Ask that the vertex be not inside a dead wire region per plane. 0 means not in a dead region. |
|  vtx_dead_V |  |  |
|  vtx_dead_Y |  |  |
|  vtx_linelen_U_v | (vector<float>*)0x52c2c20 | A vector per plane which is storing the 2D line length of the cyan line in the debug image. This is pre-matching so that we can see if there are some small clusters coming out but are to small to matched across planes. These vectors are of same length as vtx_xing_U/V/Y |
|  vtx_linelen_V_v | (vector<float>*)0x5441fa0 |  |
|  vtx_linelen_Y_v | (vector<float>*)0x543bfa0 |  |
|  vtx_linefrac_U_v | (vector<float>*)0x3b11160 | A vector per plane which store the line fraction per cluster coming out of the vetex before matching. This is the ratio of the particle pixels which lie inside the cyan line of thickness 3. Fractional pixel coverage. These have the same length as vtx_charge_U/V/Y. The line fraction is a function in SelNueID.cxx called "MaximizeLineFraction" and is thickness 3 |
|  vtx_linefrac_V_v | (vector<float>*)0x3b09a10 |  |
|  vtx_linefrac_Y_v | (vector<float>*)0x3af6550 |  |
|  edge_dist_v | (vector<float>*)0x3afcc80 | This is 2D distance, per plane of the vertex from the edge of the image. This is like "Wall distance" or 2D distance to the edge of the detector  |
|  edge_n_cosmic_v | (vector<int>*)0x3b15350 | Number of cosmics tagged per plane, the number of cosmic coming into the image |
|  edge_cosmic_vtx_dist_v | (vector<float>*)0x5432f20 | The 2D distance per plane of the vertex to the nearest cosmic ray. This can be used for Michel analysis |
|  edge_cosmic_end_vtx_dist_v | (vector<float>*)0x543ef50 | 2D distance per plane of the vertex to the nearest end of point of a cosmic ray. This parameter can also be used for Michel analysis or even high energy 1mu1p |
|  par1_theta | 0.83465 | Reconstructed theta direction of the particle -- See Object2D.h line L140. Theta=0 phi=0 is full Z beam direction |
|  par1_phi | -1.22938 | Reconstructed phi direction of the particle -- See Object2D.h line L140 |
|  par1_length | 33.0672 | Particle 3D length -- this cheap length estimation which does not use 3D tracking. It works by reconstructed the 3D of the particle using a PCA of charge weighted direction (see ShowerTools.cxx). Then we project all pixels onto the 3D line and find the pixel farthest away from the vertex. The distance between the vertex and this pixel is the 3D length |
|  par1_score | 1.05147 | Matching IoU score for the particle cluster. A value of 1 means that two clusters on separate plane span the exact same X distance. |
|  par1_dx1 | -0.632683 | Unit vector in the direction of the particle direction. This is found using shower reco's code for charge weighted direcetion |
|  par1_dy1 | 0.741062 |  |
|  par1_dz1 | 0.224812 |  |
|  par1_dx2 | -0.614363 | Unit vector in the direction of the particle. This used the cyan lines only, it does not use charge information, to estimate the 3D direction of the particle. The angular resolution is better if you use dx1/dy1/dz1 since it used charge information |
|  par1_dy2 | 0.747226 |  |
|  par1_dz2 | 0.2534 |  |
|  par1_nplanes | 3 | Number of planes this particle was reconstructed on |
|  par1_planes_v | (vector<int>*)0x5823df0 | This vector of length 3 (number of planes) tells you exactly which plane the particle reconstructed from. Can help isolate which planes have the reconstructed cluster -- it's a vector of 0 (no cluster) or 1 (yes cluster) |
|  par1_xdead_v | (vector<int>*)0x5833d10 | Vector of length 3 (number of planes) that tells you if your cluster crosses a dead region on that plane. Can be useful of there is talk of a dead region cut (good region cut) |
|  par1_end_pt_v | (vector<float>*)0x5843c30 | This is the 3D end point of the particle (x,y,z) location -- 3D location of end of cyan line |
|  par1_cosmic_dist_v | (vector<float>*)0x5853b50 | This the distance per plane (vector size 3) of the particle to the nearest cosmic |
|  par1_cosmic_dist_end_v | (vector<float>*)0x5863ad0 | The distance per plane of the particle end point to a cosmic ray |
|  par1_cosmic_end_dist_v | (vector<float>*)0x5873a50 | The distance per plane of the cosmic ray end point to the particle |
|  par1_cosmic_end_dist_end_v | (vector<float>*)0x58839d0 | The distance per plane of the cosmic ray end point to the end point of the particle |
|  par1_n_polygons_U | 2 | The number of reconstructed polygons -- these are the red convex hull bounding polygons surrouned by the blue "brem" triangle.  |
|  par1_n_polygons_V | 3 |  |
|  par1_n_polygons_Y | 4 |  |
|  par1_linelength_U | 80.5459 | The 2D line length per plane, the length of the cyan line |
|  par1_linelength_V | 90.4067 |  |
|  par1_linelength_Y | 69.0526 |  |
|  par1_linefrac_U | 0.681818 | The line fraction per plane. It the number of pixels encolsed in the cyan line divided by the number of pixels in the cluster |
|  par1_linefrac_V | 0.700617 |  |
|  par1_linefrac_Y | 0.635593 |  |
|  par1_linefrac_empty_U | 0.466814 | Fraction of zero pixels enclosed by the cyan line. Ratio of number of zero pixels divided by line area |
|  par1_linefrac_empty_V | 0.454327 |  |
|  par1_linefrac_empty_Y | 0.38587 |  |
|  par1_linedx_U | -0.757668 | The 2D "dx" direction of the particle. X component of 2D unit vector along cyan line. +X direction in microboone coordinates |
|  par1_linedx_V | -0.635698 |  |
|  par1_linedx_Y | -0.93352 |  |
|  par1_linedy_U | -0.652641 | The 2D "dy" direction of the particle. Z component of 2D unit vector along cyan line. +Z direction in microboone coordinates |
|  par1_linedy_V | 0.771938 |  |
|  par1_linedy_Y | 0.358525 |  |
|  par1_line_vtx_density_U | 0.839506 | This is the ratio of number of non-zero pixels within a 5 pixel radius of the vertex, divided by the circle area. There one failure for the vertexing finding code when there is a larger EM shower from cosmic rays, or there is a noise waveform there a vertex can be placed in a blob of charge |
|  par1_line_vtx_density_V | 0.493827 |  |
|  par1_line_vtx_density_Y | 0.444444 |  |
|  par1_line_vtx_coverage_U | 0.969697 | This is the ratio of the number of non-zero pixels covered by both particle lines extending from the vertex to the 5 pixel circle boundary divided by the total number of pixels in both the circle and the lines |
|  par1_line_vtx_coverage_V | 0.8 |  |
|  par1_line_vtx_coverage_Y | 0.71875 |  |
|  par1_line_vtx_charge_U | 860.695 | This ADC sum of pixels inside the radius 5 circle around the vertex |
|  par1_line_vtx_charge_V | 803.747 |  |
|  par1_line_vtx_charge_Y | 739.015 |  |
|  par1_line_mean_dist_U | 8.07832 | Average distance from pixel to cyan line inside the red cluster. Could be a good measure of shower-tude |
|  par1_line_mean_dist_V | 6.55946 |  |
|  par1_line_mean_dist_Y | 5.41079 |  |
|  par1_line_max_dist_U | 20.5183 | The maximum pixel distance to the cyan line |
|  par1_line_max_dist_V | 17.8045 |  |
|  par1_line_max_dist_Y | 11.1803 |  |
|  par1_line_first_half_linefrac_U | 0.877863 | The line fraction for the first half of the cyan line |
|  par1_line_first_half_linefrac_V | 0.961538 |  |
|  par1_line_first_half_linefrac_Y | 0.741007 |  |
|  par1_line_second_half_linefrac_U | 0.565611 | The line fraction for the second half of the cyan line |
|  par1_line_second_half_linefrac_V | 0.525773 |  |
|  par1_line_second_half_linefrac_Y | 0.567442 |  |
|  par1_triangle_mid_to_edge_U | 6.37238 | This a way to detect simple 2D scattering. Is the distance of the end of cyan line to the yellow triangles (that is bounding box one) edge point |
|  par1_triangle_mid_to_edge_V | 7.08468 |  |
|  par1_triangle_mid_to_edge_Y | 4.04196 |  |
|  par1_triangle_height_U | 80.6938 | This is the yellow (bounding triangle) height (2D pixel count) |
|  par1_triangle_height_V | 90.6837 |  |
|  par1_triangle_height_Y | 68.4688 |  |
|  par1_triangle_emptyarearatio_U | 4.49046 | The ratio of the bounding triangle (yellow) to the particle area (white cluster) |
|  par1_triangle_emptyarearatio_V | 3.56586 |  |
|  par1_triangle_emptyarearatio_Y | 2.34659 |  |
|  par1_triangle_emptyarea_U | 914.5 | The difference in area between the triangle and the particle |
|  par1_triangle_emptyarea_V | 691.5 |  |
|  par1_triangle_emptyarea_Y | 355.5 |  |
|  par1_triangle_baselength_U | 28.8083 | Base length of the the bounding (yellow) triangle |
|  par1_triangle_baselength_V | 21.0691 |  |
|  par1_triangle_baselength_Y | 18.0259 |  |
|  par1_triangle_area_U | 1162.33 | This is 1/2 * B * H of yellow triangle. Physical triangle size in pixel scale ^2 |
|  par1_triangle_area_V | 955.314 |  |
|  par1_triangle_area_Y | 617.106 |  |
|  par1_triangle_brem_U | 1 | Number of detached "radiation" - looks inside the blue triangle for any charge that is not part of the main cluster. 6 pixels required corresponds to around 25 MeV |
|  par1_triangle_brem_V | 1 |  |
|  par1_triangle_brem_Y | 3 |  |
|  par1_triangle_coverage_U | 0.892351 | Ratio of number of particle pixels inside the yellow triangle to the number of particle pixels. |
|  par1_triangle_coverage_V | 0.84984 |  |
|  par1_triangle_coverage_Y | 0.887324 |  |
|  par1_brem_triangle_coverage_U | 1 | Ratio of number of particle pixels inside the larger blue triangle |
|  par1_brem_triangle_coverage_V | 0.99361 |  |
|  par1_brem_triangle_coverage_Y | 1 |  |
|  par1_brem_idx_U | 1 | This is the index in the polygon vector in analysis to follow which marks the start of detached clusters |
|  par1_brem_idx_V | 2 |  |
|  par1_brem_idx_Y | 1 |  |
|  par1_expand_charge_U | 14140.3 | The total pixel value sum of all charge clustered inside the larger blue triangle -- this is used for energy estimate in the analysis |
|  par1_expand_charge_V | 14258.7 |  |
|  par1_expand_charge_Y | 16679.8 |  |
|  par1_dqdx_U | 109.887 | The median dQdx for the particle inside 3 centimeters from the vertex. It's pix/cm -- it is computed using standard larlite shower reconstruction code. Same code for CCPi0 analysis |
|  par1_dqdx_V | 133.673 |  |
|  par1_dqdx_Y | 56.8958 |  |
|  par1_dqdx_step_U | 0.3 | This is 3D step for dQdx in the analysis variable to follow.  |
|  par1_dqdx_step_V | 0.3 |  |
|  par1_dqdx_step_Y | 0.3 |  |
|  par1_dqdx_pitch_U | 0.853913 | This is the pitch of the particle w.r.t the U,V,Y wire planes and it represents the cosine of the angle w.r.t the wire plane. |
|  par1_dqdx_pitch_V | 0.63341 |  |
|  par1_dqdx_pitch_Y | 0.66457 |  |
|  par1_dqdx_U_v | (vector<float>*)0x63b6dc0 | The actual dQdx profile as a function of dX starting at the vertex location. So if you take the first 3 centimeters of this vector and take the median value you will get "par1_dqdx_U/V/Y". This is useful is you want to look at the full spectrum  |
|  par1_dqdx_V_v | (vector<float>*)0x63c6e50 |  |
|  par1_dqdx_Y_v | (vector<float>*)0x63d6fa0 |  |
|  par1_tdqdx_U_v | (vector<float>*)0x6416f50 | The truncated dQdx spectrum which applies a windowed truncated mean to the dQdx profile above. Each bin has a width of 0.3cm. The window size is 3 cm (10 bins) and the cut off value is a sigma > 0.5 |
|  par1_tdqdx_V_v | (vector<float>*)0x6426fe0 |  |
|  par1_tdqdx_Y_v | (vector<float>*)0x6437130 |  |
|  par1_length3d_U | 28.508 | This the 3D length estimate from the U, V, Y plane separately |
|  par1_length3d_V | 40.8561 |  |
|  par1_length3d_Y | 29.8374 |  |
|  par1_showerfrac_U | 1 | The fraction of the cluster which is labelled as shower type |
|  par1_showerfrac_V | 0.811111 |  |
|  par1_showerfrac_Y | 1 |  |
|  par1_numberdefects_U_v | (vector<int>*)0x6535160 | The number of defects per polygon. Vector of integers which counts the number of defects 5 pixels or larger in size. |
|  par1_numberdefects_V_v | (vector<int>*)0x65450e0 |  |
|  par1_numberdefects_Y_v | (vector<int>*)0x6555070 |  |
|  par1_numberdefects_ns_U_v | (vector<int>*)0x6594e80 | The number of defects per polygon which does not includes the two convex edges connected to the vertex. |
|  par1_numberdefects_ns_V_v | (vector<int>*)0x65a4e00 |  |
|  par1_numberdefects_ns_Y_v | (vector<int>*)0x65b4d90 |  |
|  par1_largestdefect_U_v | (vector<float>*)0x65f4ba0 | The largest defect per polygon in pixel scale. The maximum distance between the hull and the defect point per polygon |
|  par1_largestdefect_V_v | (vector<float>*)0x6604b20 |  |
|  par1_largestdefect_Y_v | (vector<float>*)0x6614ab0 |  |
|  par1_smallestdefect_U_v | (vector<float>*)0x66548c0 | The smallest defect per polygon in pixel scale. The minimum distance between the hull and the defect point per polygon |
|  par1_smallestdefect_V_v | (vector<float>*)0x6664840 |  |
|  par1_smallestdefect_Y_v | (vector<float>*)0x66747d0 |  |
|  par1_largestdefect_ns_U_v | (vector<float>*)0x66b45e0 | The largest defect per polygon in pixel scale does not includes the two convex edges connected to the vertex point. |
|  par1_largestdefect_ns_V_v | (vector<float>*)0x66c4560 |  |
|  par1_largestdefect_ns_Y_v | (vector<float>*)0x66d44f0 |  |
|  par1_smallestdefect_ns_U_v | (vector<float>*)0x6714300 | The smallest defect per polygon in pixel scale does not includes the two convex edges connected to the vertex point. |
|  par1_smallestdefect_ns_V_v | (vector<float>*)0x6724280 |  |
|  par1_smallestdefect_ns_Y_v | (vector<float>*)0x6734210 |  |
|  par1_emptyarearatio_U_v | (vector<float>*)0x6774020 | The ratio of the hull area to the contour area. The countour line encloses the white pixels. Invert this and it tells something about the empty space |
|  par1_emptyarearatio_V_v | (vector<float>*)0x6783fa0 |  |
|  par1_emptyarearatio_Y_v | (vector<float>*)0x6793f30 |  |
|  par1_emptyarea_U_v | (vector<float>*)0x67d3d40 | Difference between hull area (red) and number of white pixels (contour area) |
|  par1_emptyarea_V_v | (vector<float>*)0x67e3cc0 |  |
|  par1_emptyarea_Y_v | (vector<float>*)0x67f3c50 |  |
|  par1_pocketarea_U_v | (vector<float>*)0x6833a60 | Same as empty area, area sum of the empty space |
|  par1_pocketarea_V_v | (vector<float>*)0x68439e0 |  |
|  par1_pocketarea_Y_v | (vector<float>*)0x6853970 |  |
|  par1_pocketarea_ns_U_v | (vector<float>*)0x6893780 | Same as empty area, excludes the two edges which are next to the vertex |
|  par1_pocketarea_ns_V_v | (vector<float>*)0x68a3700 |  |
|  par1_pocketarea_ns_Y_v | (vector<float>*)0x68b3690 |  |
|  par1_poly_area_U_v | (vector<float>*)0x68f34a0 | Area of the contour (total sum of non-zero pixels) |
|  par1_poly_area_V_v | (vector<float>*)0x6903420 |  |
|  par1_poly_area_Y_v | (vector<float>*)0x69133b0 |  |
|  par1_polyperimeter_U_v | (vector<float>*)0x69531c0 | Perimeter of the contour (total length around the white pixels) |
|  par1_polyperimeter_V_v | (vector<float>*)0x6963140 |  |
|  par1_polyperimeter_Y_v | (vector<float>*)0x69730d0 |  |
|  par1_polycharge_U_v | (vector<float>*)0x69b2ee0 | Sum of ADC values of white contour |
|  par1_polycharge_V_v | (vector<float>*)0x69c2e60 |  |
|  par1_polycharge_Y_v | (vector<float>*)0x69d2df0 |  |
|  par1_polyedges_U_v | (vector<int>*)0x6a12c00 | https://www.nevis.columbia.edu/~vgenty/public/edward.png |
|  par1_polyedges_V_v | (vector<int>*)0x6a22b80 |  |
|  par1_polyedges_Y_v | (vector<int>*)0x6a32b10 |  |
|  par1_polybranches_U_v | (vector<int>*)0x6a72920 | https://www.nevis.columbia.edu/~vgenty/public/edward.png |
|  par1_polybranches_V_v | (vector<int>*)0x6a828a0 |  |
|  par1_polybranches_Y_v | (vector<int>*)0x6a92830 |  |
|  par1_showerfrac_U_v | (vector<float>*)0x6ad2640 | Shower fraction per polygon |
|  par1_showerfrac_V_v | (vector<float>*)0x6ae25c0 |  |
|  par1_showerfrac_Y_v | (vector<float>*)0x6af2550 |  |
|  par1_electron_frac_U | 1.00277 | Uses the MC segment image to determine how much of the cluster is electron like |
|  par1_electron_frac_V | 1 |  |
|  par1_electron_frac_Y | 1.00258 |  |
|  par1_muon_frac_U |  | Uses the MC segment image to determine how much of the cluster is muon like |
|  par1_muon_frac_V |  |  |
|  par1_muon_frac_Y |  |  |
|  par1_proton_frac_U |  | Uses the MC segment image to determine how much of the cluster is proton like |
|  par1_proton_frac_V |  |  |
|  par1_proton_frac_Y |  |  |
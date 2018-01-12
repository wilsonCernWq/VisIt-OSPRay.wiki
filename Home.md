# VisIt-OSPRay-PIDX Integration

[VisIt](https://wci.llnl.gov/simulation/computer-codes/visit) is an Open Source, interactive, scalable, visualization, animation and analysis tool. From Unix, Windows or Mac workstations, users can interactively visualize and analyze data ranging in scale from small (<101 core) desktop-sized projects to large (>105 core) leadership-class computing facility simulation campaigns. Users can quickly generate visualizations, animate them through time, manipulate them with avariety of operators and mathematical expressions, and save the resulting images and animations for presentations. VisIt contains a rich set of visualization features to enable users to view a wide variety of data including scalar and vector fields defined on two- and three-dimensional (2D and 3D) structured, adaptive and unstructured meshes.

[OSPRay](https://github.com/wilsonCernWq/ospray) is a ray-tracing based rendering engine for high-fidelity visualization, which features interactive CPU rendering capabilities geared towards Scientific Visualization applications. Advanced shading effects such as Ambient Occlusion, shadows, and transparency can be rendered interactively, enabling new insights into data exploration.

[IDX](https://github.com/sci-visus/PIDX) data format IDX is a binary format for storing structured data such as 3D Cartesian grids. A primary use of the format is to store data produced by large-scale scientific simulations. Often times different types of analysis require the same data to be organized in different data structures to be efficient. This quickly becomes a bottleneck when the data size increases to hundreds of gigabytes or terabytes. IDX facilitates progressively streaming and multi-resolution kinds of analysis and visualization, while at the same time performs decently at other kinds of task.

This repository integrates OSPRay as the ray-casting volume rendering back-end into VisIt. It also uses PIDX as the data reader. The project is particularly sponsored by CCMSC & PSAAP II Project for visualizing their exscale simulation data. This is an on-going project, please email me for more details.

## Gallery
[[[https://github.com/wilsonCernWq/VisIt-OSPRay/blob/master/exclude/assets/magnetic-512-volume.png|alt="magnetic dataset"|height=471px|width=512px]]](https://github.com/wilsonCernWq/VisIt-OSPRay/blob/trunk/exclude/assets/magnetic-512-volume.png)

[[[https://github.com/wilsonCernWq/VisIt-OSPRay/blob/master/exclude/assets/tacc-turbulence-256-volume.png|alt="turbulence dataset"|height=471px|width=512px]]](https://github.com/wilsonCernWq/VisIt-OSPRay/blob/trunk/exclude/assets/tacc-turbulence-256-volume.png)

[[[https://github.com/wilsonCernWq/VisIt-OSPRay/blob/master/exclude/assets/CTHead.png|alt="CTHead dataset"|height=471px|width=512px]]](https://github.com/wilsonCernWq/VisIt-OSPRay/blob/trunk/exclude/assets/CTHead.png)
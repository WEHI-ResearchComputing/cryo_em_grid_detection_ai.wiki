# Cryo-EM Workflow
![Cryogenic Electron Microscopy Workflow](https://upload.wikimedia.org/wikipedia/commons/1/14/Cryogenic_electron_microscopy_workflow.svg)
Cryo-Electron Microscopy (Cryo-EM) is a powerful technique used in structural biology to visualize biological macromolecules in near-native states at atomic or near-atomic resolution. The workflow of Cryo-EM involves several key steps, each critical for obtaining high-quality structures. Below is an overview of the typical Cryo-EM workflow:

### 1. Sample Preparation
- **Vitrification**: The sample containing the molecules of interest is rapidly cooled to cryogenic temperatures without forming ice crystals. This process, called vitrification, preserves the sample in a hydrated state close to its natural environment. A thin layer of the sample is spread over a grid before being plunged into liquid ethane or a similar cryogen.

### 2. Data Collection
- **Grid Screening**: Cryo-EM grids are screened in a transmission electron microscope to identify grids with optimal ice thickness and particle distribution. This step determines the suitability of samples for high-resolution data collection.
- **Image Acquisition**: Once suitable areas are identified, a series of images or micrographs is taken at various tilts and orientations. Modern Cryo-EM uses direct electron detectors, which are more sensitive and faster than traditional film or CCD cameras, allowing for the collection of large datasets with high temporal resolution.

### 3. Image Processing
- **Motion Correction**: Electron beam-induced motion in the sample during exposure is corrected by aligning frames from each recorded movie.
- **CTF Estimation**: The Contrast Transfer Function (CTF) caused by the microscope's optics is estimated for each micrograph, which is critical for later stages of image processing.
- **Particle Picking**: Individual particles are identified and extracted from micrographs. This step can be manual, semi-automatic, or fully automatic using various software tools.
- **2D Classification**: Extracted particles are grouped into classes based on their similarity. This helps in identifying and discarding poorly aligned or non-representative particles.
- **3D Reconstruction**: Selected particles are used to reconstruct a three-dimensional volume. Initial models are refined iteratively to improve resolution and accuracy, often utilizing sophisticated algorithms to correct for orientation and position.
- **Model Building and Validation**: The final 3D map is used for atomic model building, either manually or with automated tools. The model's accuracy is validated against known structural data and chemical properties.

### 4. Structural Interpretation
- **Analysis and Interpretation**: The resulting high-resolution structure provides insights into the molecular architecture, function, and dynamics of the biological macromolecule. It allows for the identification of active sites, interaction interfaces, and conformational changes.

### 5. Reporting and Archiving
- **Documentation and Publication**: The structural findings, along with methodological details, are documented and published in scientific journals. The raw data, processed images, 3D reconstructions, and atomic models are archived in public databases (e.g., EMDB for maps and PDB for models) for community access.

# Terminology
![Cryo-em Terminologies](https://i.ibb.co/QXJdb62/Screenshot-2024-02-12-at-11-27-41-am.png)

In the context of Cryo-Electron Microscopy (Cryo-EM), various specialised terminologies are used to describe the components and processes involved in preparing and imaging samples. 

### Atlas (in Cryo-EM)
An **atlas** is a visual overview map of a Cryo-EM grid, showing different areas where samples are placed for imaging. It helps researchers identify and select specific parts of the grid for detailed study.

### Grid (in Cryo-EM)
A **grid** is a thin, metallic mesh that supports the sample in Cryo-Electron Microscopy. It's designed to be strong enough to hold the sample while allowing electrons to pass through for imaging.

### Square (Mesh) (in Cryo-EM)
A **square** or **mesh** is part of the grid's structure, consisting of lines that form small openings or holes to hold the sample for imaging.

### Hole (in Cryo-EM)
A **hole** in the grid's mesh is where the sample is placed. These openings are crucial for allowing electrons to pass through and capture images of the sample.

### Exposure (in Cryo-EM)
**Exposure** refers to the amount of electron beam dose given to the sample during imaging. It's adjusted to obtain clear images without damaging the sample.
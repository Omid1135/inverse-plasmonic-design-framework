# inverse-plasmonic-design-framework
Physics-informed inverse design framework for plasmonic nanoparticles targeting predefined resonance wavelength and FWHM. Built on 1,440 full-wave BEM simulations across 21 geometries and controlled refractive-index environments. Enables geometry–material selection for biosensing and photonic device optimization under physical constraints

📁 piml_master_complete_with_params.h5
File Overview
This HDF5 file contains the complete master dataset for Physics-Informed Machine Learning (PIML) analysis of plasmonic nanoparticles. It integrates 1,440 BEM simulations with 30 extracted plasmonic parameters, serving as the foundation for all machine learning models and visualizations in this work.

File Structure
text
piml_master_complete_with_params.h5
├── wavelengths_nm              # [121] Wavelength array (300-900 nm, 5 nm step)
├── index                        # Simulation metadata
│   ├── sim_id                  # Unique simulation identifier
│   ├── shape                   # Nanoparticle shape category
│   ├── material                # Material composition
│   └── environment             # Surrounding medium
├── parameters/                  # Extracted plasmonic parameters
│   └── index                   # [1440 × 30] Parameter matrix including:
│       ├── peak_wavelength      # Resonance peak position (nm)
│       ├── fwhm                 # Full width at half maximum (nm)
│       ├── quality_factor       # Q = λ_peak / FWHM
│       ├── scattering_efficiency # C_sca/(C_sca+C_abs)
│       ├── peak_snr             # Signal-to-noise ratio at peak
│       ├── plasmon_energy_eV    # E = 1240/λ_peak (eV)
│       ├── polarization_anisotropy # |C_x - C_y|/(C_x + C_y)
│       └── ... (26 additional parameters)
└── sim_XXXXXX/                  # Individual simulation data (1440 folders)
    ├── geometry/
    │   ├── vertices             # [3 × N] Surface vertex coordinates
    │   ├── faces                # [4 × N] Face connectivity (triangular)
    │   ├── face_areas           # [N] Area of each face
    │   └── face_normals         # [3 × N] Surface normal vectors
    ├── material/
    │   ├── epsilon_real         # [121] Real permittivity
    │   └── epsilon_imag         # [121] Imaginary permittivity
    ├── cross_sections/
    │   ├── extinction           # [2 × 121] Extinction cross-section (x,y pol)
    │   ├── scattering           # [2 × 121] Scattering cross-section
    │   └── absorption           # [2 × 121] Absorption cross-section
    └── surface_charges/
        └── real                 # [2 × N × 121] Surface charge distribution
Dataset Composition
Total simulations: 1,440

Shapes: 21 morphologies (Sphere, Rod, Torus, Triangle, Ellipsoid, 16 core-shell configurations)

Materials: 18 combinations including Au, Ag, core-shell (Ag@Au, Au@Ag, SiO2@Au, etc.)

Environments: 4 media (Air: n=1.00, Water: n=1.33, 20% Glycerol: n=1.36, 40% Glycerol: n=1.40)

Spectral range: 300-900 nm (121 points, 5 nm resolution)

Polarizations: 2 orthogonal (x, y)

Key Features
BEM-Optimized Surface Discretization: Preserves vertex coordinates, face normals, and surface charge distributions—enabling physics-informed neural networks that leverage the underlying computational physics.

Computed Parameters: 30 plasmonic parameters extracted per simulation, including peak wavelength, quality factor, scattering efficiency, polarization anisotropy, and spectral moments.

Surface Charge Data: Full wavelength-dependent surface charge distributions enabling hotspot analysis and near-field enhancement studies.

Cross-Sections: Complete extinction, scattering, and absorption spectra for both polarizations.

File Size
Size: ~1.7 GB (actual size will be displayed when you check the file)

Format: HDF5 (hierarchical data format) for efficient random access

For Download data file (piml_master_complete_with_params.h5, 1.7 GB): https://zenodo.org/api/records/18785910/draft/files/piml_master_complete_with_params.h5/content

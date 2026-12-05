![image.png](/images/key-fig.png)
**Figure 3**: Three plots showing 150,000 photons fired from a left-to-right emitter toward a detector.

## 1. **Research Question**

How can you determine the location of bones using photons?

## 2. **Model and Method**

My model is a 2D planar simulation of photons emitted from left to right with a predetermined initial energy. Each photon undergoes three types of interactions, each with a probability that depends on the material's attenuation. These interactions are Compton scattering, the photoelectric effect, and pair production. The linear attenuation coefficient is determined by multiplying the material's mass attenuation coefficient by its density. The mass attenuation coefficient is a function of the photon's energy. I found NIST cross-section tables relating photon energy to the mass attenuation coefficients of water and cortical bone (Berger et al., *XCOM*) and fitted a polynomial to each material's data to create a continuous function of energy.

##### **Compton Scattering**
Compton scattering is modeled using rejection sampling to determine the scattering angle. The rejection-sampling distribution follows the Klein-Nishina formula ("Compton Cross Section"):

$$\frac{d\sigma_{KN}}{d\mu} = \pi r_e^2(\frac{k'}{k})^2[\frac{k'}{k}+\frac{k}{k'}+\mu^2-1]$$

Here, $\mu = cos(\theta)$, and $\theta$ is the scattering angle. The values $k$ and $k'$ are the ratios of the incoming and outgoing photon energies to the electron rest-mass energy. That is, $k=\frac{E_p}{m_ec^2}$ and $k'=\frac{E_p'}{m_ec^2}$. The rejection-sampling loop terminates when it samples an angle that falls under the upper-bound envelope (Peng).

The photon loses a portion of its energy, determined by the scattering angle, and continues in a new, deflected direction ("Compton Scattering"). If its energy falls below the cutoff, the photon is deactivated.

##### **Photoelectric Effect**
The photoelectric effect is modeled as the absorption of the photon ("Photoelectric Effect"). In the photon-transport portion of my simulation, the photon is deactivated, and its last recorded position is its position at the interaction.

##### **Pair Production**
This interaction can occur only for photons with energies above 1.022 MeV. When it occurs, a photon turns into a positron and an electron (Berger et al., *XCOM*). The positron is explicitly modeled in the simulation. Its average travel distance in the material is determined by the continuous slowing down approximation (CSDA) range of an electron (Berger et al., *Stopping-Power & Range Tables*). Electron data are used as an approximation because cross-sectional information is available through ESTAR. NIST does not provide a database specifically for positrons, but electrons and positrons have very similar CSDA ranges (Chabot).

The CSDA range is then fitted with a polynomial function. At the interaction, the positron is created, travels the appropriate distance as determined by the CSDA fit, and then produces two photons, each with an energy of 0.5011 MeV, emitted 180 degrees apart.

##### **Program Info**
I used object-oriented programming to create a Particle class with properties including position, direction, and energy. Materials are modeled as uniform rectangles with clearly defined boundaries. Particles are processed sequentially in a stack. If they leave the water region or their energy falls below the cutoff, they are deactivated. Their final positions at deactivation are plotted. The program runs until all particles are deactivated.

## 3. **Validation**

![image.png](/images/validity.png)

**Figure 1**: Histogram of final photon positions

Many photons end up behind the line of emission, as expected from Compton backscattering. Most photons end up to the right, with their counts decreasing exponentially. This shape is also expected from the exponential nature of radiation transport (Bielajew).

![image-2.png](/images/beer-lambert.png)

**Figure 2**: Beer-Lambert Law for Radiation Transport

According to the Beer-Lambert law (Bielajew), the photon intensity decreases to zero by x = 200 cm. Both figures have a similar shape and distribution. However, the Beer-Lambert law applies to attenuation of any type. A photon undergoing Compton scattering is considered "attenuated" by the Beer-Lambert law. In reality, it continues traveling, but with less energy and in a different direction ("Incoherent (Compton) Scattering").

## 4. **Key Result**

![image.png](/images/key-fig.png)

**Figure 3**: Three plots showing 150,000 photons fired from a left-to-right emitter toward a detector.

Many photons are backscattered because Compton scattering has a significant probability at 0.06 MeV. Additionally, photons are more likely to pass through water than bone. From the detector's point of view, there is a clear gap in the middle. By looking at the detector histogram, we can reasonably infer that the bone lies between y = 50 and 150 cm. The left diagram confirms that the bone is in that region. The bone's "shadow" on the detector illustrates how X-rays work.

## 5. **Limitations and Next Step**

1. The simulation is 2D, so energy is not conserved. During interactions such as Compton scattering, photons are scattered in three dimensions and can scatter into or out of the screen ("Compton Scattering"). However, because the simulation is simplified to 2D, the direction vector is projected onto the 2D plane.

2. One limitation is that I modeled positron movement using the CSDA range of electrons (Berger et al., *Stopping-Power & Range Tables*). This is because NIST does not provide a dedicated cross-section database for positron CSDA ranges. However, this is not a major limitation because positron and electron CSDA ranges are very similar (Chabot).

3. Another limitation is that I chose not to model coherent (Rayleigh) scattering (Berger et al., *XCOM*). Initially, this was because the project focused more on modeling photon and electron transport, and coherently scattered photons were expected to exit the medium anyway. However, as the project scope changed to medical imaging, coherent scattering should have been taken into account.

4. This simulation does not model secondary photon radiation effects, other than photons produced by positrons after pair production. Because I do not include electrons, the simulation does not produce Bremsstrahlung photons from accelerating electrons (Rogers and Bielajew). As a result, real photon transport could produce more photons than the simulation.

For future work, I would add coherent scattering to the interaction possibilities and calculate its attenuation coefficients. Additionally, I would add more materials to model how more than two attenuation planes affect photon transport. For example, I would add an air pocket, which would show a higher number of photons reaching the detector in the "shadow" of that pocket.

## 6. **Decision Log**

1. I did not model electron transport because the project focuses on X-ray imaging. Electrons are not counted by this detector, and simulating them would greatly increase the computational cost. For example, a single electron fired at 1 MeV could produce around 10-14 electrons before reaching its cutoff energy and being terminated. Simulating 1,000 photons could require simulating around 10,000 electrons, not counting photons produced by pair production. For the scope of this project, electron transport is not feasible.

2. 2D simulation. The photons start at x = 0 and travel to the edge of the water region. This makes the simulation easier to create. A 3D simulation would add another dimension to the model, along with more complicated geometry and scattering calculations. This also makes the bone's impact on the detector easier to see in the histogram.

3. I fit the bone photoelectric attenuation polynomial piecewise around the absorption edges. Because the photon-energy data are discrete, the photoelectric attenuation values have large spikes. I split the data at repeated energy values and fit a degree-5 polynomial in log-log space within each interval. This allows the model to be both continuous and more accurate. However, the residuals still show absolute differences up to $1e2$ in magnitude.

## 7. **AI and Help Statement**

This project idea is credited to Professor Reinsberg. He suggested doing a radiation-transport project instead of a proton-proton collision project. He also answered many of my questions about photon interactions in materials, particularly clarifying my understanding of Compton scattering, the photoelectric effect, and pair production. He also suggested fitting the cross-section tables with polynomials to create continuous functions of energy that return attenuation values.

Stephan Foster, the TA, is credited with suggesting a medical-imaging project in which I could observe a "shadow" on a detector and use its histogram to estimate the bone's location.

I used AI to clarify my understanding, especially of the Klein-Nishina rejection-sampling method. It helped me find sources that explained the material, including the Geant4 document. AI also helped me understand CSDA versus mass stopping power and why I should use CSDA to model electron and positron movement.

## 8. **Going Further**

![image.png](/images/scattered.png)

**Figure 4**: Photon and Electron model

The figure above shows the trajectory of a single photon emitted from x = 0. As it travels through the medium, it undergoes Compton scattering, producing secondary electrons (red circles) and changing direction ("Compton Scattering"). The initial rays are longer than the later rays. As the photon's energy decreases, attenuation increases, and the average distance it travels before an interaction decreases (Bielajew; Berger et al., *XCOM*), leading to more electrons being emitted. The photon changes direction multiple times throughout its life, sometimes turning completely around. The initial photon energy is 5 MeV.

## 9. **Works Cited**

Berger, M. J., et al. *Stopping-Power & Range Tables for Electrons, Protons, and Helium Ions*. NIST Standard Reference Database 124, National Institute of Standards and Technology, [https://doi.org/10.18434/T4NC7P](https://doi.org/10.18434/T4NC7P).

---. *XCOM: Photon Cross Sections Database*. NIST Standard Reference Database 8, National Institute of Standards and Technology, Nov. 2010, www.nist.gov/pml/xcom-photon-cross-sections-database.

Bielajew, Alex F. *The Monte Carlo Simulation of Radiation Transport*. University of Michigan, 1 Aug. 2001, websites.umich.edu/~nersa590/basics.pdf.

Chabot, George. "How Do Positron and Electron Ranges Compare?" *Health Physics Society*, 23 Apr. 2007, hps.org/publicinformation/ate/q6240/.

"Compton Scattering." *Physics Reference Manual 11.4 Documentation*, Geant4 Collaboration, CERN, geant4.web.cern.ch/documentation/dev/prm_html/PhysicsReferenceManual/electromagnetic/gamma_incident/compton/compton.html.

"Compton Cross Section." *Physics 389: Experiments in Modern and Applied Physics*, Rutgers University, www.physics.rutgers.edu/~eandrei/389/compton%20cross%20section.pdf.

Hirayama, H. *Lecture Notes of Radiation Transport Calculation by Monte Carlo Method*. KEK Internal 2000-20, High Energy Accelerator Research Organization (KEK), Mar. 2001, rcwww.kek.jp/research/egs/kek/egs4/mcl_en.pdf.

"Incoherent (Compton) Scattering." *OpenMC Documentation*, OpenMC Development Team, docs.openmc.org/en/stable/methods/photon_physics.html#incoherent-compton-scattering.

Peng, Roger D. "Rejection Sampling." *Advanced Statistical Computing*, Bookdown, 2022, bookdown.org/rdpeng/advstatcomp/rejection-sampling.html.

"Photoelectric Effect." *Radiopaedia*, radiopaedia.org/articles/photoelectric-effect.

Rogers, D. W. O. "Monte Carlo Techniques in Radiotherapy." *Physics in Canada*, vol. 58, no. 2, 2002, pp. 63–70, people.physics.carleton.ca/~drogers/pubs/papers/MC_inRadiotherapy_PiCanada58_2002_63_70.pdf.

Rogers, D. W. O., and A. F. Bielajew. *Monte Carlo Techniques of Electron and Photon Transport for Radiation Dosimetry*. National Research Council of Canada, 1990, people.physics.carleton.ca/~drogers/pubs/papers/RB90.pdf.

---. *Monte Carlo Techniques of Electron and Photon Transport for Radiation Dosimetry* (Revised). Carleton University, people.physics.carleton.ca/~drogers/pubs/papers/rev_RB90.pdf.

Woosley, Stan. "Lecture 6: Radiation Transport." *Astronomy 112*, University of California, Santa Cruz, www.ucolick.org/~woosley/ay112-14/lectures/lecture6.4x.pdf.

Xu, Yuan, et al. "Metropolis Monte Carlo Simulation Scheme for Fast Scattered X-Ray Photon Calculation in CT." *Optics Express*, vol. 27, no. 2, 2019, p. 1262, [https://doi.org/10.1364/oe.27.001262](https://doi.org/10.1364/oe.27.001262).

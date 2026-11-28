---
permalink: /research/
title: "Research"
author_profile: true
---

{% include toc %}
{% include base_path %}


## CIERA REU

### Introduction

During my 2026 REU research project at CIERA in Northwestern, I worked with data from the TolTEC camera to improve the relative and absolute alignment process for observations, choose the best reduction parameters for a finalized image of the nearby star forming region Rho Oph A, and validate the resulting image. I was also able to produce preliminary Beta values for a few protostars.

### Results

Using Enhanced Cross-Correlation Maximization, I created and outlined a modified TolTEC image alignment method in order to fix previously discovered blurring issues. Image positioning was corrected by finding the centroid of the Young Stellar Object VLA 1623-243, and comparing the FITS file WCS position of the centroid to the protostar's position as queried from Simbad. I also generated an image of Rho Oph A, focusing on finding the number of removed eigenmodes via PCA cleaning that balanced atmospheric removal with flux retention. I found that my alignment method resulted in a less blurry and more sharp final image. I also found that there were minimal differences between our resolution-smoothed TolTEC image and a previous JCMT image of Rho Oph A. Finally, using a simple method of aperture photometry to find fluxes, I calculated Beta values for a few protostars off by a factor of 2 from known values. This difference occured due to larger TolTEC fluxes relative to the JCMT fluxes, and is small enough to be connected to the higher extended dust emission values seen in the TolTEC image, which is a positive sign towards the validity of the TolTEC image of Rho Oph A.

### Presentations & Publication

I made and presented the following poster at the Adler Planetarium, CIERA, Carleton, and St. Olaf:

![2026 TolTEC Rho Oph A Research Poster]({{ base_path }}/images/Morris Maxwell Summer 2026 Poster.PNG)
Download: [PDF]({{ base_path }}/files/Morris Maxwell Summer 2026 Poster.pdf)

I will be presenting an iPoster on this project at the 2027 AAS Conference.


## Carleton

### Introduction

Over the Summer of 2025 at Carleton, I built an optical instrument that could move across the Sun’s disk in specified patterns, with the goal of characterizing an instrumental problem observed by a previous experiment. I am currently analyzing the solar spectral data from this instrument.

### Results

Previous data obtained by the LHR at UC Boulder contained both long-term and short-term drifts in the solar antenna pattern. My goal was to understand the short-term drift, which severely limited the LHR's precision (10 cm/s is the goal for Earth-analog ground-based RV detection). The instrument consisted of two piezo-actuated mirrors directing sunlight towards a 1550 nm single-mode fiber collimator. The first mirror was sent Python-generated voltage signals via LabView in order to move across the Sun in desired patterns. The second mirror automatically adjusted itself to maintain maximal fiber output power. Ryan Terrien, Max Kingston, and I tested the apparatus at Carleton, then connected it to an LHR at Bates College for data collection. Analyzing this data, I have found line center shifts between patterns based on their positions with respect to the Sun's rotational axis, which match with the expected Doppler shifts. More analysis is pending.

### Apparatus Diagram

![2026 LHR Mirror Project Diagram]({{ base_path }}/images/Screenshot 2026-11-22 173508.png)

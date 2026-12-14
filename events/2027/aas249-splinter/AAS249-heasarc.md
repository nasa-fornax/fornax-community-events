(aas249-heasarc)=
# Module 4:  High-Energy Astrophysics - Cloud Data Discovery and Analysis

## Agenda

| Time | Topic | Presenter | Notebook |
|---|---|---|---|
| 2:30–2:35 (5 min) | HEASARC Overview | Tess Jaffe | |
| 2:35–2:55 (20 min) | Discovering HEASARC data| Tess Jaffe, Duy Nguyen, Abdu Zoghbi | [HEASARC Astroquery Notebook](https://heasarc.github.io/heasarc-tutorials/tutorials/heasarc_service_skills/heasarc_data/astroquery-data-acquisition.html)|
| 2:55–3:15 (20 min) | New HEASARC tools on Fornax| Abdu Zoghbi | |
| 3:15–3:35 (20 min) | What does a HEA workflow look like on Fornax?  | David Turner| |
| 3:35–3:55 (20 min) | Multi-wavelength SPHEREx & X-ray analysis| Mike Corcoran| |

## Session Overview

### HEASARC Overview

We briefly introduce the High Energy Astrophysics Science Archive Research Center (HEASARC), what we do, and our involvement with NASA's Fornax Initiative.

### Discovering HEASARC data

We walk through the different ways of discovering and accessing HEASARC data:
- Using the Xamin web portal to produce a download script.
- Identifying and downloading relevant data with HEASARC's Astroquery submodule.

Additionally, we touch on a new upcoming HEASARC data portal, and a project to allow natural language searching of HEASARC data holdings with AI.

### New HEASARC tools on Fornax

Several new HEASARC tools have been added to Fornax, to help provide a better experience analyzing high energy data. We introduce
and demonstrate the following:
- A brand-new version of WebSpec (the browser-based version of XSPEC).
- FViewer, the brand-new replacement for HEASoft's legacy `fv` FITS viewer.
- A new plugin for showing XSPEC plots in Fornax's Jupyter interface.

We also talk about the `notebook-intelligence` plugin, which has recently been made available on Fornax to support scientists who wish to bring their AI API keys to the platform.

### What do high-energy workflows look like on Fornax?

We present a demonstration of how you can do high-energy astrophysics analyses on Fornax, using a [HEASARC-Tutorials](https://heasarc.github.io/heasarc-tutorials/) notebook on a multi-object, multi-observation, NICER analysis.

### Working with X-ray and SPHEREx data on Fornax

We walk through a demonstration notebook that produces combined X-ray - Infrared (SPHEREx) SEDs on Fornax.

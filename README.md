# AML RNA-seq: Leukemic Stem Cells & Treatment Resistance

*Note: This repo is still a work in progress. Our main research question is locked in, though our exact analysis pipeline and notes will change as we dig further into the data.*

## Quick Intro: What are AML and LSCs?

If you are new to blood cancer biology, here is the basic rundown:

- **AML (Acute Myeloid Leukemia):** A fast-growing cancer of the blood and bone marrow (the spongy tissue inside bones where new blood cells are made). It affects about 5 in 100,000 adults each year and is most common in people aged 65 and older. Chemotherapy can clear most of the cancer and put patients into remission, but the cancer comes back (relapses) at a very high rate.
- **LSCs (Leukemic Stem Cells):** Normally, healthy blood stem cells (called **HSPCs**) produce all of our red blood cells, white blood cells, and platelets. When these cells—or sometimes even normal non-stem cells—pick up certain genetic mutations, they turn into LSCs. LSCs sit at the root of the disease: they drive AML, pump out massive amounts of abnormal leukemia cells, and can restart the entire cancer if transplanted into immunodeficient mice.

## Research Question

**What is the role of Leukemic Stem Cells (LSCs) in therapeutic resistance in AML?**

Specifically, our main target is to figure out **why some LSCs are immune to chemotherapy while most of the others aren't**.

## Biological Background

From our literature review so far, there are three main biological factors tied to why LSCs survive treatment and drive relapse:

1. **Post-Therapy LSC Survival & New Antigens:** Chemotherapy wipes out most bulk leukemia cells and even many LSCs, leaving behind a small surviving subpopulation. In patients who relapse, new surface markers (antigens) often appear after therapy, raising questions about how these surviving cells adapt and respond differently to treatment, as well as what gaps exist in current drugs meant to inhibit LSCs.
2. **Bone Marrow Inflammation & T-Cell Exhaustion:** Recent studies show that LSCs release extracellular vesicles and inflammatory signals that remodel the surrounding bone marrow neighborhood, making it harder for healthy blood stem cells to grow while helping resistant LSCs thrive. At the same time, constant exposure to AML markers keeps cancer-killing T cells stuck in "fighting mode" with no break. Over time, T cells become exhausted and push inhibitory receptors (like PD-1 and TIM-3) onto their surface. AML cells release signals that bind to those receptors and shut down the immune attack. While checkpoint blocker drugs can interrupt that binding, they stop working once T cells hit *terminal exhaustion* and targeted drugs in general struggle when the surrounding environment is heavily inflamed without hurting healthy cells too.
3. **Age & Baseline Inflammation:** AML mostly affects older adults (around 60–70+ years old). Because their immune systems have been responding to antigens for decades, their bodies tend to sit at a higher baseline level of inflammation, which reshapes the bone marrow environment and may influence how leukemia cells respond to therapy.

## Potential Directions for Our Research Question

As we move into the RNA-seq analysis, here are the main angles we are considering to tackle why certain LSCs survive chemo:

- **Comparing Resistant vs. Sensitive LSCs:** Looking at gene expression differences between the LSCs that survive chemotherapy and the ones that get wiped out, including post-therapy surface antigen changes in relapsed patients.
- **Inflammation & Microenvironment Signaling:** Checking how inflammatory pathways and extracellular vesicle signaling in the bone marrow relate to LSC survival and T-cell exhaustion.
- **Age-Related Differences:** Exploring whether the bone marrow environment and immune cells coordinate differently in younger vs. older AML patients after chemotherapy.

## References

- **Cleveland Clinic** – General overview of Acute Myeloid Leukemia (AML). [Cleveland Clinic](https://my.clevelandclinic.org/health/diseases/6212-acute-myeloid-leukemia-aml)
- **Bonnet & Dick (1997)** – Covers what LSCs are and how they were first discovered. [PubMed](https://pubmed.ncbi.nlm.nih.gov/9212098/)
- **Vetrie et al. (2020)** – A good starting overview comparing LSCs in CML and AML. [Nature](https://www.nature.com/articles/s41568-019-0230-9)
- **Checkpoint Inhibitor Resistance** – Looks at the immune environment around leukemia cells and why targeted therapy is tough in a dysregulated setting. [ProQuest](https://www.proquest.com/scholarly-journals/overcoming-resistance-immune-checkpoint-inhibitor/docview/3399227202/se-2)
- **Clonal Dynamics & Relapse** – Shows (with a small dataset) that a rising clone or leftover leukemia cells after treatment doesn't automatically mean the cells have adapted or that the patient will relapse. [PubMed](https://pubmed.ncbi.nlm.nih.gov/35122908/)
- **Inflammation in AML** – Explains how inflammation reshapes the bone marrow environment in human AML, which ties into age-related inflammation risks. [PubMed](https://pubmed.ncbi.nlm.nih.gov/37470778/)

## Team

The literature review and biological background for this project were put together by Leksy and Melissa, while Lucas and I are handling the RNA-seq analysis and this repo:

- **Leksy** – Literature review
- **Melissa** – Literature review
- **Lucas** – RNA-seq analysis
- **Eric** – RNA-seq analysis & repo
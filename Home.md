<p align="center">
  <a href="https://code.hlrs.de/TOPIO/BigWhoop">
    <picture>
      <source 
        media="(prefers-color-scheme: dark)" 
        srcset="https://raw.githubusercontent.com/ptvogler/BigWhoop/main/docs/img/Logo-dark.svg"
      />
      <img 
        alt="BigWhoop" 
        src="https://raw.githubusercontent.com/ptvogler/BigWhoop/main/docs/img/Logo-light.svg" 
      />
    </picture>
  </a>
</p>
<h1 align="center">High‑Performance JPEG 2000‑Based Compression for Scientific Simulations</h1>

BigWhoop is an open‑source compression library built on the JPEG 2000 standard, specifically engineered for the high‑performance computing (HPC) community. By leveraging JPEG 2000’s wavelet‑based, lossless compression techniques, BigWhoop enables researchers and engineers to dramatically shrink the I/O volume and memory footprint of massive simulation datasets without sacrificing scientific fidelity.

Key goals of BigWhoop include:

* **High‑quality, scalable reconstruction** – Guarantees that decompressed data retain the visual and quantitative quality needed for scientific analysis.
* **Error resilience** – Incorporates robust error‑detection and correction mechanisms to protect against data corruption during transmission or storage, ensuring reliable recovery of simulation results.
* **Expandability** – Provides a modular architecture that allows developers to plug in custom wavelet filters, entropy coders, or metadata handlers, facilitating ongoing research and feature extensions.
* **Applicability** – Handles a broad spectrum of scientific data shapes, from simple vectors (1‑D) and matrices (2‑D) to volumetric fields (3‑D) and spatio‑temporal cubes (4‑D), making it applicable to many domains such as fluid dynamics, climate modeling, and astrophysics.

BigWhoop thus provides a practical solution for scientists seeking to accelerate data movement, lower storage costs, and improve overall simulation productivity.

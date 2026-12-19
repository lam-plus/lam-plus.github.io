---
layout: page
lang: en
title: Technical Outputs
permalink: /en/publications/technological-products/
alt_lang: /pt/publicacoes/produtos-tecnologicos/
---

<section class="page-shell content-page">
	<h1>Technical Outputs</h1>

	<p>Software and documentation developed at LAM+. For Avaatech XRF-CS data, start with quality control, then move on to exploration and post-processing.</p>

	<div class="card-grid publication-list technical-output-grid">
		<article class="card publication-card technical-output-card">
			<p class="technical-output-stage">Step 1 · Quality control · v2.0.0</p>
			<h2>LAM+ Core QC</h2>
			<a class="technical-output-preview" href="https://doi.org/10.5281/zenodo.21855319">
				<img src="{{ '/assets/img/publications/core-qc-zenodo.png' | relative_url }}" alt="Zenodo record for LAM+ Core QC" width="1180" height="640" loading="lazy">
			</a>
			<p>Validates the original Avaatech XRF-CS workbook and runs five automated quality checks. Flags measurements by depth and exports an Excel report while preserving the original data.</p>
			<p class="technical-output-credit">André Belém, Igor Venâncio, and Ana Luiza Albuquerque</p>
			<ul class="technical-output-links">
				<li><a href="https://doi.org/10.5281/zenodo.21855319">Zenodo record</a></li>
				<li><a href="https://github.com/lam-plus/lamplus-Avaatech-QC/releases/latest">Download on GitHub</a></li>
				<li><a href="https://www.protocols.io/view/lam-avaatech-xrf-core-scanner-quality-control-prot-q26g7q1d1lwz/v1">Protocol on protocols.io</a></li>
			</ul>
		</article>
		<article class="card publication-card technical-output-card">
			<p class="technical-output-stage">Step 2 · Exploration and post-processing · v1.0.0</p>
			<h2>LAM+ Core Explorer</h2>
			<a class="technical-output-preview" href="https://doi.org/10.5281/zenodo.25304659">
				<img src="{{ '/assets/img/publications/core-explorer-zenodo.png' | relative_url }}" alt="Zenodo record for LAM+ Core Explorer" width="1180" height="640" loading="lazy">
			</a>
			<p>Builds composite depth, applies age models and quality masks, and explores elemental data using principal component analysis after a centered log-ratio (CLR) transformation. Exports workbooks and figures.</p>
			<p class="technical-output-credit">João Marcelo Ballalai</p>
			<ul class="technical-output-links">
				<li><a href="https://doi.org/10.5281/zenodo.25304659">Zenodo record</a></li>
				<li><a href="https://github.com/JMBallalai/LAMplus-Core-Explorer/releases/latest">Download on GitHub</a></li>
			</ul>
		</article>
	</div>

	<p><a class="button-link" href="{{ '/en/publications/' | relative_url }}">All publications</a></p>
</section>

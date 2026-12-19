---
layout: page
lang: pt
title: Produções Técnicas
permalink: /pt/publicacoes/produtos-tecnologicos/
alt_lang: /en/publications/technological-products/
---

<section class="page-shell content-page">
	<h1>Produções Técnicas</h1>

	<p>Softwares e documentação desenvolvidos no LAM+. Para dados do Avaatech XRF-CS, comece pelo controle de qualidade e siga para a exploração e o pós-processamento.</p>

	<div class="card-grid publication-list technical-output-grid">
		<article class="card publication-card technical-output-card">
			<p class="technical-output-stage">Etapa 1 · Controle de qualidade · v2.0.0</p>
			<h2>LAM+ Core QC</h2>
			<a class="technical-output-preview" href="https://doi.org/10.5281/zenodo.21855319">
				<img src="{{ '/assets/img/publications/core-qc-zenodo.png' | relative_url }}" alt="Registro de LAM+ Core QC no Zenodo" width="1180" height="640" loading="lazy">
			</a>
			<p>Valida a planilha original do Avaatech XRF-CS e aplica cinco testes automáticos de qualidade. Sinaliza medições por profundidade e exporta um relatório em Excel, preservando os dados originais.</p>
			<p class="technical-output-credit">André Belém, Igor Venâncio e Ana Luiza Albuquerque</p>
			<ul class="technical-output-links">
				<li><a href="https://doi.org/10.5281/zenodo.21855319">Registro no Zenodo</a></li>
				<li><a href="https://github.com/lam-plus/lamplus-Avaatech-QC/releases/latest">Baixar no GitHub</a></li>
				<li><a href="https://www.protocols.io/view/lam-avaatech-xrf-core-scanner-quality-control-prot-q26g7q1d1lwz/v1">Protocolo no protocols.io</a></li>
			</ul>
		</article>
		<article class="card publication-card technical-output-card">
			<p class="technical-output-stage">Etapa 2 · Exploração e pós-processamento · v1.0.0</p>
			<h2>LAM+ Core Explorer</h2>
			<a class="technical-output-preview" href="https://doi.org/10.5281/zenodo.25304659">
				<img src="{{ '/assets/img/publications/core-explorer-zenodo.png' | relative_url }}" alt="Registro de LAM+ Core Explorer no Zenodo" width="1180" height="640" loading="lazy">
			</a>
			<p>Monta a profundidade composta, aplica modelos de idade e máscaras de qualidade, e permite explorar os dados elementares com análise de componentes principais após transformação log-ratio centrada (CLR). Exporta planilhas e figuras.</p>
			<p class="technical-output-credit">João Marcelo Ballalai</p>
			<ul class="technical-output-links">
				<li><a href="https://doi.org/10.5281/zenodo.25304659">Registro no Zenodo</a></li>
				<li><a href="https://github.com/JMBallalai/LAMplus-Core-Explorer/releases/latest">Baixar no GitHub</a></li>
			</ul>
		</article>
	</div>

	<p><a class="button-link" href="{{ '/pt/publicacoes/' | relative_url }}">Todas as publicações</a></p>
</section>

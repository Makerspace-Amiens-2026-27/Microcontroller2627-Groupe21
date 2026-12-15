---
layout: home
nav_order: 1
title: Accueil
permalink: /
---

<style>
  .hero-arcade {
    background: radial-gradient(circle at top right, rgba(56, 189, 248, 0.16), transparent 55%),
                radial-gradient(circle at bottom left, rgba(168, 85, 247, 0.16), transparent 55%),
                #16181d;
    border: 1px solid rgba(56, 189, 248, 0.35);
    border-radius: 16px;
    padding: 2rem;
    margin-bottom: 2rem;
    box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
  }
  .hero-badge {
    display: inline-block;
    background: rgba(56, 189, 248, 0.15);
    color: #38bdf8;
    border: 1px solid rgba(56, 189, 248, 0.4);
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
  }
  .hero-title {
    margin: 0.8rem 0 0.6rem 0 !important;
    font-size: 2.2rem !important;
    font-weight: 800;
    background: linear-gradient(90deg, #38bdf8, #a855f7, #f472b6);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
  }
  .cards-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
    gap: 1rem;
    margin: 1.5rem 0 2.5rem 0;
  }
  .card-item {
    background: #1b1e24;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 12px;
    padding: 1.2rem;
    transition: transform 0.2s ease, border-color 0.2s ease;
  }
  .card-item:hover {
    transform: translateY(-3px);
    border-color: #38bdf8;
  }
  .card-step {
    color: #38bdf8;
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 0.35rem;
  }
  .media-box {
    border-radius: 14px;
    overflow: hidden;
    border: 1px solid rgba(255, 255, 255, 0.12);
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.45);
    margin: 1rem 0 2rem 0;
  }
</style>

<div class="hero-arcade">
  <span class="hero-badge">Projet ESP32-S3 · Groupe 21</span>
  <h1 class="hero-title">Console Portable Rétro</h1>
  <p style="color: #cbd5e1; font-size: 1.02rem; line-height: 1.6; margin-bottom: 1.4rem;">
    Conception complète d'une console de jeu portable articulée autour d'un microcontrôleur <strong>Seeed Studio XIAO ESP32-S3</strong> : prototypage sur breadboard, routage PCB sous KiCad, programmation temps réel et boîtier sur mesure imprimé en 3D.
  </p>
  <div>
    <a href="{{ site.gh_edit_repository }}" class="btn btn-primary fs-5 mr-2 mb-2">Notre repo GitHub</a>
    <a href="https://cad.onshape.com/" class="btn fs-5 mb-2">Notre projet sur Onshape</a>
  </div>
</div>

<div class="cards-grid">
  <div class="card-item">
    <div class="card-step">01 · Électronique</div>
    <strong>XIAO ESP32-S3 &amp; PCB</strong>
    <p style="font-size: 0.88rem; color: #9ca3af; margin: 0.4rem 0 0 0;">Écran TFT SPI ST7789, joystick 2 axes, bouton poussoir, buzzer et circuit routé sous KiCad.</p>
  </div>
  <div class="card-item">
    <div class="card-step">02 · Code Embarqué</div>
    <strong>Firmware Temps Réel</strong>
    <p style="font-size: 0.88rem; color: #9ca3af; margin: 0.4rem 0 0 0;">Développement sous PlatformIO avec boucle non bloquante (<code>millis()</code>) à 60 FPS.</p>
  </div>
  <div class="card-item">
    <div class="card-step">03 · Mécanique 3D</div>
    <strong>Coque façon Game Boy</strong>
    <p style="font-size: 0.88rem; color: #9ca3af; margin: 0.4rem 0 0 0;">Modélisation CAO sous Onshape et fabrication par impression 3D au MakerSpace.</p>
  </div>
</div>

## Le projet en 3D

<div class="media-box">
  {% include model3d.html src="assets/models/Otto}
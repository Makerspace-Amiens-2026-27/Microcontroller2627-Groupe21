---
layout: home
nav_order: 1
title: Accueil
permalink: /
---

<!-- SECTION HERO EN 2 COLONNES -->
<div class="hero-grid">
  <div class="hero-left">
    <span class="badge-neon">Projet ESP32-S3 · Groupe 21</span>
    <h1>Console Portable Rétro</h1>
    <p>De la breadboard au circuit imprimé sur mesure : conception complète d'une console de jeu portable articulée autour d'un microcontrôleur <strong>Seeed Studio XIAO ESP32-S3</strong>.</p>
    <div class="hero-actions">
      <a href="{{ site.gh_edit_repository }}" class="btn btn-primary">Notre repo GitHub</a>
      <a href="https://cad.onshape.com/" class="btn">Notre projet sur Onshape</a>
    </div>
  </div>
  <div class="hero-right">
    <div class="spec-box">
      <div class="spec-title">// FICHE TECHNIQUE</div>
      <ul>
        <li><span>MCU</span> <strong>XIAO ESP32-S3 (Dual-Core)</strong></li>
        <li><span>Écran</span> <strong>TFT SPI ST7789 (3.3V)</strong></li>
        <li><span>Contrôles</span> <strong>Joystick 2 axes + Bouton</strong></li>
        <li><span>Audio</span> <strong>Buzzer passif PWM</strong></li>
        <li><span>CAO &amp; PCB</span> <strong>Onshape &amp; KiCad</strong></li>
      </ul>
    </div>
  </div>
</div>

<!-- CARTES DE NAVIGATION RAPIDE -->
<h2>Explorer la documentation</h2>

<div class="nav-cards">
  <a href="conception/" class="nav-card">
    <div class="card-tag">01 · ARCHITECTURE</div>
    <h3>Conception &amp; Schémas</h3>
    <p>Brochage de la carte, architecture matérielle, schémas électriques et routage PCB sous KiCad.</p>
  </a>

  <a href="fabrication/etape-1.html" class="nav-card">
    <div class="card-tag">02 · PROTOTYPAGE</div>
    <h3>Fabrication &amp; 3D</h3>
    <p>Impression 3D de la coque façon Game Boy, soudure des composants et assemblage final.</p>
  </a>

  <a href="journal/Journal%20du%20Groupe/" class="nav-card">
    <div class="card-tag">03 · SUIVI</div>
    <h3>Journal de bord</h3>
    <p>Comptes-rendus détaillés séance par séance, tests des modules et résolution des bugs.</p>
  </a>

  <a href="equipe.html" class="nav-card">
    <div class="card-tag">04 · GROUPE 21</div>
    <h3>L'équipe projet</h3>
    <p>Présentation des membres du groupe, répartition des rôles et organisation du travail.</p>
  </a>
</div>

<!-- MODÈLE 3D INTERACTIF -->
<h2>Le projet en 3D</h2>

<div class="media-frame">
  {% include model3d.html src="assets/models/Otto.glb" alt="Modèle 3D de la console" %}
</div>

<!-- POSTER DU PROJET -->
<h2>Poster</h2>

<div class="media-frame">
  ![Poster du projet](assets/images/poster.jpg)
</div>

<!-- VIDÉO DE PRÉSENTATION -->
<h2>Vidéo</h2>

<div class="media-frame">
  <video src="assets/images/intro_amiens.mp4" controls title="Présentation du projet" style="width: 100%; display: block;"></video>
</div>
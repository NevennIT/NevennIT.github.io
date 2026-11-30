<script setup>
import SectionHeader from './SectionHeader.vue'
import BaseButton from './BaseButton.vue'
import { intro, experiences, education, skills, extras } from '../data/parcours'
import { t, tr } from '../i18n'

// « 02 — Parcours » : présentation (nom, profil, CV), frise des expériences, formation, compétences, informations
// (contenu : content/parcours.json). Un texte vide n'est pas affiché.
const has = (v) => !!(v && String(tr(v)).trim())
</script>

<template>
  <section id="parcours" class="nv-section" aria-labelledby="parcours-title">
    <div class="nv-container">
      <SectionHeader id="parcours-title" index="02" :label="t('parcours.label')" :title="t('parcours.title')" :lead="t('parcours.lead')" />

      <div v-if="intro.name || has(intro.profile)" v-reveal:rise class="nv-parcours__intro">
        <div>
          <p v-if="intro.name" class="nv-parcours__name">{{ intro.name }}</p>
          <p v-if="has(intro.profile)" class="nv-parcours__profile lead">{{ tr(intro.profile) }}</p>
        </div>
        <BaseButton v-if="intro.cv" :href="intro.cv" variant="primary" :label="t('parcours.cv')" icon="arrow-down" download />
      </div>

      <div class="nv-parcours">
        <div class="nv-parcours__main">
          <h3 v-reveal:fade class="nv-parcours__h label">{{ t('parcours.experience') }}</h3>
          <ol class="nv-timeline">
            <li v-for="(xp, i) in experiences" :key="i" v-reveal:rise="Math.min(i, 4) * 80" class="nv-timeline__item" :class="{ 'is-todo': xp.todo }">
              <p class="nv-timeline__period label">{{ tr(xp.period) }}</p>
              <h4 class="nv-timeline__role title">{{ tr(xp.role) }}</h4>
              <p class="nv-timeline__org small">{{ tr(xp.org) }}<template v-if="has(xp.place)"> · {{ tr(xp.place) }}</template></p>
              <p v-if="has(xp.text)" class="nv-timeline__text body">{{ tr(xp.text) }}</p>
              <ul v-if="xp.tags && xp.tags.length" class="nv-tags">
                <li v-for="tag in xp.tags" :key="tag" class="nv-tag label">{{ tag }}</li>
              </ul>
              <span v-if="xp.todo" class="nv-todo label">{{ t('parcours.todo') }}</span>
            </li>
          </ol>
        </div>

        <aside class="nv-parcours__side">
          <h3 v-reveal:fade class="nv-parcours__h label">{{ t('parcours.education') }}</h3>
          <ul class="nv-parcours__list">
            <li v-for="(ed, i) in education" :key="i" v-reveal="i * 80" class="nv-parcours__edu" :class="{ 'is-todo': ed.todo }">
              <p class="label nv-timeline__period">{{ tr(ed.period) }}</p>
              <p class="nv-parcours__edu-title">{{ tr(ed.title) }}</p>
              <p v-if="has(ed.org)" class="small nv-timeline__org">{{ tr(ed.org) }}</p>
              <p v-if="has(ed.text)" class="small nv-timeline__org">{{ tr(ed.text) }}</p>
              <span v-if="ed.todo" class="nv-todo label">{{ t('parcours.todo') }}</span>
            </li>
          </ul>

          <h3 v-reveal:fade class="nv-parcours__h label">{{ t('parcours.skills') }}</h3>
          <dl class="nv-skills">
            <div v-for="(s, i) in skills" :key="i" v-reveal="i * 60" class="nv-skills__group">
              <dt class="small">{{ tr(s.group) }}</dt>
              <dd>
                <ul class="nv-tags">
                  <li v-for="(item, j) in s.items" :key="j" class="nv-tag small nv-skills__item">{{ tr(item) }}</li>
                </ul>
              </dd>
            </div>
          </dl>

          <template v-if="extras.length">
            <h3 v-reveal:fade class="nv-parcours__h label">{{ t('parcours.more') }}</h3>
            <dl v-reveal class="nv-parcours__extras">
              <div v-for="(x, i) in extras" :key="i">
                <dt class="small">{{ tr(x.label) }}</dt>
                <dd class="small">{{ tr(x.value) }}</dd>
              </div>
            </dl>
          </template>
        </aside>
      </div>
    </div>
  </section>
</template>

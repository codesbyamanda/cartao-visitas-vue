
<template>
  <main class="page">
    <!-- Background blobs -->
    <div class="blob blob-1"></div>
    <div class="blob blob-2"></div>
    <div class="blob blob-3"></div>

    <section class="card" :class="{ flipped: cardFlipped }">
      <!-- FRONT FACE -->
      <div class="card-face card-front">
        <!-- Top glow bar -->
        <div class="glow-bar"></div>

        <div class="header">
          <div class="avatar-wrapper" @click="triggerConfetti">
            <img class="avatar" :src="foto" alt="Foto de perfil" />
          </div>

          <div class="header-text">
            <span class="tag">
              <span class="tag-dot"></span>
              Disponível para oportunidades
            </span>
            <h1 class="nome">{{ nome }}</h1>
            <p class="cargo">{{ cargo }}</p>
            <div class="location">
              <svg class="loc-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10 2C7.24 2 5 4.24 5 7c0 4.25 5 11 5 11s5-6.75 5-11c0-2.76-2.24-5-5-5Zm0 6.5a1.5 1.5 0 1 1 0-3 1.5 1.5 0 0 1 0 3Z" fill="currentColor"/></svg>
              {{ cidade }}
            </div>
          </div>
        </div>

        <!-- Bio rotativa -->
        <div class="bio-box">
          <transition name="slide-bio" mode="out-in">
            <p class="bio" :key="indiceApresentacao">{{ apresentacaoAtual }}</p>
          </transition>
          <button class="btn-ghost btn-sm" @click="trocarApresentacao">
            <span>↺</span> Trocar frase
          </button>
        </div>

        <!-- Ações -->
        <div class="actions">
          <button class="btn-primary" @click="mostrarContato = !mostrarContato">
            <svg v-if="!mostrarContato" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10 4C5.58 4 2 7.13 2 10c0 2.87 3.58 6 8 6s8-3.13 8-6c0-2.87-3.58-6-8-6Zm0 9a3 3 0 1 1 0-6 3 3 0 0 1 0 6Zm0-4.8a1.8 1.8 0 1 0 0 3.6 1.8 1.8 0 0 0 0-3.6Z" fill="currentColor"/></svg>
            <svg v-else viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3.28 2.22a.75.75 0 0 0-1.06 1.06l2.2 2.2C2.96 6.66 2 8.25 2 10c0 2.87 3.58 6 8 6 1.6 0 3.1-.45 4.36-1.2l2.36 2.36a.75.75 0 1 0 1.06-1.06L3.28 2.22ZM10 14c-3.56 0-6.5-2.5-6.5-4 0-.93.72-2.02 1.9-2.87l1.1 1.1A3 3 0 0 0 10 13a2.98 2.98 0 0 0 1.53-.42l.96.96C11.7 13.83 10.87 14 10 14Zm4.06-1.46-.02-.02a5.97 5.97 0 0 0 2.46-2.52C16.5 10 13.56 7.5 10 7.5c-.62 0-1.22.08-1.78.22L6.88 6.38A8.16 8.16 0 0 1 10 6c4.42 0 8 3.13 8 4 0 1.1-1.44 2.7-3.94 3.54Z" fill="currentColor"/></svg>
            {{ mostrarContato ? 'Ocultar contato' : 'Ver contato' }}
          </button>
          <button class="btn-secondary" @click="cardFlipped = true">
            <svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M7 3a1 1 0 0 0 0 2h6a1 1 0 1 0 0-2H7ZM4 7a1 1 0 0 1 1-1h10a1 1 0 1 1 0 2H5a1 1 0 0 1-1-1ZM2 11a2 2 0 0 1 2-2h12a2 2 0 0 1 2 2v4a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2v-4Z" fill="currentColor"/></svg>
            Ver mais
          </button>
        </div>

        <!-- Contato -->
        <transition name="fade-slide">
          <div v-if="mostrarContato" class="contact-box">
            <a v-for="c in contatos" :key="c.label" class="contact-item" :href="c.href" target="_blank">
              <span class="c-icon" v-html="c.icon"></span>
              <span class="c-info">
                <strong>{{ c.label }}</strong>
                <span>{{ c.valor }}</span>
              </span>
            </a>
          </div>
        </transition>

        <!-- Skills -->
        <section class="section">
          <h2 class="section-title">
            <svg class="section-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11.3 2.3a.75.75 0 0 1 .2.82L9.87 7.5H14a.75.75 0 0 1 .56 1.25l-6.5 7.5A.75.75 0 0 1 6.75 15.5l1.63-4.38H4.5a.75.75 0 0 1-.56-1.25l6.5-7.5a.75.75 0 0 1 .86-.17Z" fill="currentColor"/></svg>
            Habilidades
          </h2>
          <div class="skills">
            <span
              v-for="(skill, i) in habilidades"
              :key="skill"
              class="skill"
              :style="{ animationDelay: i * 0.06 + 's' }"
            >
              {{ skill }}
            </span>
          </div>
        </section>

        <!-- Contador de visitas -->
        <footer class="footer">
          <div class="visit-counter">
            <span class="visit-label">Visitas</span>
            <span class="visit-number">{{ contadorVisitas }}</span>
          </div>
          <button class="btn-ghost btn-sm" @click="contadorVisitas++">
            + Registrar visita
          </button>
        </footer>
      </div>

      <!-- BACK FACE -->
      <div class="card-face card-back">
        <div class="glow-bar glow-bar-back"></div>

        <button class="btn-back" @click="cardFlipped = false">
          <svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11.78 4.22a.75.75 0 0 1 0 1.06L7.06 10l4.72 4.72a.75.75 0 1 1-1.06 1.06l-5.25-5.25a.75.75 0 0 1 0-1.06l5.25-5.25a.75.75 0 0 1 1.06 0Z" fill="currentColor"/></svg>
          Voltar
        </button>

        <h2 class="back-title">Sobre mim</h2>
        <ul class="about-list">
          <li>
            <span class="about-icon">
              <svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10.394 2.08a1 1 0 0 0-.788 0l-7 3a1 1 0 0 0 0 1.84L5 8.163V13a1 1 0 0 0 .553.894l4 2a1 1 0 0 0 .894 0l4-2A1 1 0 0 0 15 13V8.163l2-1.082V13a1 1 0 1 0 2 0V7a1 1 0 0 0-.606-.92l-8-3ZM3.34 7 10 10.28 16.66 7 10 3.72 3.34 7ZM7 9.37v3.04l3 1.5 3-1.5V9.37L10 11.28 7 9.37Z" fill="currentColor"/></svg>
            </span>
            <div><strong>Formação</strong><p>{{ formacao }}</p></div>
          </li>
          <li>
            <span class="about-icon">
              <svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10 18a8 8 0 1 0 0-16 8 8 0 0 0 0 16Zm3.536-11.536a.75.75 0 0 1 0 1.06l-4 4a.75.75 0 0 1-1.06 0l-2-2a.75.75 0 1 1 1.06-1.06l1.47 1.47 3.47-3.47a.75.75 0 0 1 1.06 0Z" fill="currentColor"/></svg>
            </span>
            <div><strong>Objetivo</strong><p>{{ objetivo }}</p></div>
          </li>
          <li>
            <span class="about-icon">
              <svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M11 3a1 1 0 1 0-2 0v1a1 1 0 1 0 2 0V3ZM4.22 4.22a1 1 0 0 1 1.41 0l.71.7a1 1 0 1 1-1.41 1.42l-.71-.71a1 1 0 0 1 0-1.41ZM15.07 5.63a1 1 0 0 0-1.41-1.41l-.71.7a1 1 0 1 0 1.41 1.42l.71-.71ZM2 10a1 1 0 0 1 1-1h1a1 1 0 1 1 0 2H3a1 1 0 0 1-1-1Zm14-1h1a1 1 0 1 1 0 2h-1a1 1 0 1 1 0-2ZM10 6a4 4 0 1 0 0 8 4 4 0 0 0 0-8Zm-6 8a1 1 0 0 0 0 2h12a1 1 0 1 0 0-2H4Z" fill="currentColor"/></svg>
            </span>
            <div><strong>Interesses</strong><p>{{ areaInteresse }}</p></div>
          </li>
        </ul>

        <h2 class="back-title mt">
          <svg class="section-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M2 4a1 1 0 0 1 1-1h14a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4Zm0 6a1 1 0 0 1 1-1h14a1 1 0 0 1 1 1v2a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-2Zm1 5a1 1 0 1 0 0 2h14a1 1 0 1 0 0-2H3Z" fill="currentColor"/></svg>
          Projetos
        </h2>
        <div class="projects">
          <article
            v-for="(projeto, i) in projetos"
            :key="projeto.titulo"
            class="project-card"
            :style="{ animationDelay: i * 0.1 + 's' }"
          >
            <div class="project-number">0{{ i + 1 }}</div>
            <h3>{{ projeto.titulo }}</h3>
            <p>{{ projeto.descricao }}</p>
          </article>
        </div>
      </div>
    </section>

    <!-- Confetti pieces -->
    <div v-if="showConfetti" class="confetti-container">
      <div
        v-for="n in 30"
        :key="n"
        class="confetti-piece"
        :style="confettiStyle(n)"
      ></div>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'

const nome = 'Amanda Ribeiro'
const cargo = 'Estudante de Desenvolvimento Front-end'
const cidade = 'Salvador — Bahia'
const formacao = 'Curso superior em Análise e Desenvolvimento de sistemas | Especialização em Desenvolvimento Full-Stack | Pós-Graduação em Desenvolvimento Front-End'
const objetivo = 'Atuar com desenvolvimento front-end criando interfaces bonitas, acessíveis e funcionais.'
const areaInteresse = 'Front-end, UI/UX e aplicações web modernas.'

const foto = '/icon-perfil.jpg'

const contatos = [
  {
    label: 'Email', valor: 'mail@email.com', href: 'mailto:mail@email.com',
    icon: `<svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M3 4a2 2 0 0 0-2 2v8a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2V6a2 2 0 0 0-2-2H3Zm0 1.5h14c.28 0 .5.22.5.5v.34L10 11.1 2.5 6.34V6c0-.28.22-.5.5-.5Zm-.5 2.16 7.13 4.47a.75.75 0 0 0 .74 0L17.5 7.66V14a.5.5 0 0 1-.5.5H3a.5.5 0 0 1-.5-.5V7.66Z" fill="currentColor"/></svg>`
  },
  {
    label: 'Telefone', valor: '(00) 00000-0000', href: 'tel:00000000000',
    icon: `<svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M6.6 2.1A1.5 1.5 0 0 0 5.05 2H3.5A1.5 1.5 0 0 0 2 3.5C2 11.51 8.49 18 16.5 18a1.5 1.5 0 0 0 1.5-1.5v-1.55a1.5 1.5 0 0 0-1.1-1.45l-2.7-.67a1.5 1.5 0 0 0-1.48.4l-.86.86a11.53 11.53 0 0 1-5.45-5.45l.86-.86a1.5 1.5 0 0 0 .4-1.48L7.5 3.6a1.5 1.5 0 0 0-.9-1.5Z" fill="currentColor"/></svg>`
  },
  {
    label: 'LinkedIn', valor: 'linkedin.com/in/codesbyamanda', href: 'https://linkedin.com/in/codesbyamanda',
    icon: `<svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M5.77 4.5a1.27 1.27 0 1 1-2.54 0 1.27 1.27 0 0 1 2.54 0ZM3.36 7h2v9h-2V7Zm3.5 0h1.93v1.23h.03c.26-.5 1.01-1.44 2.5-1.44 2.68 0 3.18 1.76 3.18 4.05V16h-2v-4.69c0-1.12-.02-2.56-1.56-2.56-1.57 0-1.8 1.22-1.8 2.48V16h-2V7Z" fill="currentColor"/></svg>`
  },
  {
    label: 'GitHub', valor: 'github.com/codesbyamanda', href: 'https://github.com/codesbyamanda',
    icon: `<svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M10 2a8 8 0 0 0-2.53 15.59c.4.07.55-.17.55-.38v-1.33c-2.23.48-2.7-1.07-2.7-1.07-.36-.92-.89-1.17-.89-1.17-.73-.5.05-.49.05-.49.8.06 1.23.83 1.23.83.71 1.22 1.87.87 2.32.66.07-.52.28-.87.5-1.07-1.77-.2-3.63-.89-3.63-3.95 0-.87.31-1.58.83-2.14-.08-.2-.36-1.01.08-2.1 0 0 .68-.22 2.22.83a7.7 7.7 0 0 1 4.04 0c1.54-1.05 2.22-.83 2.22-.83.44 1.09.16 1.9.08 2.1.52.56.83 1.27.83 2.14 0 3.07-1.87 3.75-3.65 3.94.29.25.54.73.54 1.48v2.19c0 .21.14.46.55.38A8 8 0 0 0 10 2Z" fill="currentColor"/></svg>`
  },
]

const apresentacoes = [
  'Olá! Sou dedicada, curiosa e apaixonada por tecnologia. Gosto de transformar ideias em interfaces intuitivas e agradáveis. ✨',
  'Tenho foco em desenvolvimento web e construo minha trajetória com carinho em cada linha de código e pixel de interface. 🚀',
  'Acredito que bom código e bom design andam juntos. Estou sempre aprendendo e buscando evoluir. 💪'
]

const indiceApresentacao = ref(0)
const apresentacaoAtual = ref(apresentacoes[0])
const mostrarContato = ref(false)
const contadorVisitas = ref(1)
const cardFlipped = ref(false)
const showConfetti = ref(false)

const habilidades = ['HTML', 'CSS', 'JavaScript', 'Vue.js', 'Git', 'Responsividade', 'Figma', 'Acessibilidade']

const projetos = [
  { titulo: 'Landing Page Responsiva', descricao: 'Projeto com foco em responsividade, organização visual e adaptação para diferentes telas.' },
  { titulo: 'Lista de Tarefas', descricao: 'Aplicação interativa para praticar componentes, eventos e manipulação de dados.' },
  { titulo: 'Portfólio Pessoal', descricao: 'Página para apresentar informações, habilidades e projetos de forma profissional.' }
]

function trocarApresentacao() {
  indiceApresentacao.value = (indiceApresentacao.value + 1) % apresentacoes.length
  apresentacaoAtual.value = apresentacoes[indiceApresentacao.value]
}

function triggerConfetti() {
  showConfetti.value = true
  setTimeout(() => showConfetti.value = false, 2000)
}

const colors = ['#ff6b6b','#ffd93d','#6bcb77','#4d96ff','#ff922b','#cc5de8']
function confettiStyle(n) {
  return {
    left: (Math.random() * 100) + '%',
    background: colors[n % colors.length],
    animationDuration: (0.8 + Math.random() * 1) + 's',
    animationDelay: (Math.random() * 0.4) + 's',
    width: (6 + Math.random() * 8) + 'px',
    height: (6 + Math.random() * 8) + 'px',
    borderRadius: Math.random() > 0.5 ? '50%' : '2px',
  }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap');


/* ===== Reset & Base ===== */


.page {
  min-height: 100vh;
  background: #0d0d14;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 32px 16px;
  font-family: 'DM Sans', sans-serif;
  position: relative;
  overflow: hidden;
}

/* ===== Background Blobs ===== */
.blob {
  position: fixed;
  border-radius: 50%;
  filter: blur(80px);
  opacity: 0.18;
  pointer-events: none;
  animation: drift 12s ease-in-out infinite alternate;
}
.blob-1 { width: 500px; height: 500px; background: #7c3aed; top: -100px; left: -100px; }
.blob-2 { width: 400px; height: 400px; background: #0ea5e9; bottom: -80px; right: -60px; animation-delay: -4s; }
.blob-3 { width: 300px; height: 300px; background: #f472b6; top: 50%; left: 50%; transform: translate(-50%,-50%); animation-delay: -8s; }

@keyframes drift {
  from { transform: translate(0, 0) scale(1); }
  to   { transform: translate(30px, 20px) scale(1.08); }
}

/* ===== Card Shell (3D flip) ===== */
.card {
  width: 100%;
  max-width: 680px;
  perspective: 1200px;
  position: relative;
  z-index: 1;
  transform-style: preserve-3d;
  transition: transform 0.7s cubic-bezier(.4,2,.6,1);
}
.card.flipped { transform: rotateY(180deg); }

.card-face {
  background: rgba(255,255,255,0.04);
  backdrop-filter: blur(24px);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 28px;
  padding: 36px;
  backface-visibility: hidden;
  box-shadow: 0 32px 80px rgba(0,0,0,0.5), 0 0 0 1px rgba(255,255,255,0.05);
}

.card-back {
  position: absolute;
  top: 0; left: 0; right: 0;
  transform: rotateY(180deg);
}

/* ===== Glow Bar ===== */
.glow-bar {
  height: 3px;
  border-radius: 99px;
  background: linear-gradient(90deg, #7c3aed, #0ea5e9, #f472b6);
  margin-bottom: 28px;
  animation: shimmer 3s linear infinite;
  background-size: 200% auto;
}
.glow-bar-back {
  background: linear-gradient(90deg, #f472b6, #0ea5e9, #7c3aed);
}
@keyframes shimmer {
  to { background-position: 200% center; }
}

/* ===== Header ===== */
.header {
  display: flex;
  gap: 20px;
  align-items: flex-start;
  margin-bottom: 24px;
}

.avatar-wrapper {
  position: relative;
  flex-shrink: 0;
  cursor: pointer;
  transition: transform 0.2s;
}
.avatar-wrapper:hover { transform: scale(1.06) rotate(-2deg); }
.avatar-wrapper:active { transform: scale(0.96); }

.avatar {
  width: 88px;
  height: 88px;
  border-radius: 22px;
  object-fit: cover;
  display: block;
  border: 2px solid transparent;
  background: linear-gradient(#0d0d14, #0d0d14) padding-box,
              linear-gradient(135deg, #7c3aed, #0ea5e9, #f472b6) border-box;
}
.avatar-ring {
  position: absolute; inset: -4px;
  border-radius: 26px;
  border: 2px solid transparent;
  background: linear-gradient(transparent, transparent) padding-box,
              linear-gradient(135deg,#7c3aed,#0ea5e9,#f472b6) border-box;
  pointer-events: none;
}
.avatar-hint {
  position: absolute;
  bottom: -8px; right: -8px;
  font-size: 18px;
  animation: float 2s ease-in-out infinite;
}
@keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-4px)} }

.header-text { flex: 1; }

.tag {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  background: rgba(110,231,183,0.12);
  color: #6ee7b7;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.05em;
  padding: 4px 10px;
  border-radius: 99px;
  border: 1px solid rgba(110,231,183,0.2);
  margin-bottom: 10px;
  text-transform: uppercase;
}
.tag-dot {
  width: 6px; height: 6px;
  background: #6ee7b7;
  border-radius: 50%;
  animation: pulse 1.5s ease-in-out infinite;
}
@keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.3} }

.nome {
  font-family: 'Syne', sans-serif;
  font-size: clamp(22px, 4vw, 30px);
  font-weight: 800;
  color: #f8fafc;
  line-height: 1.1;
  letter-spacing: -0.02em;
  margin-bottom: 4px;
}

.cargo {
  font-size: 14px;
  color: #94a3b8;
  font-weight: 400;
  margin-bottom: 6px;
}

.location {
  font-size: 12px;
  color: #64748b;
  display: flex;
  align-items: center;
  gap: 4px;
}
.loc-icon { width: 14px; height: 14px; color: #64748b; flex-shrink: 0; }

/* ===== Bio ===== */
.bio-box {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 16px;
  padding: 18px 20px;
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.bio {
  color: #cbd5e1;
  font-size: 14px;
  line-height: 1.7;
  font-style: italic;
  min-height: 48px;
}

/* Bio transition */
.slide-bio-enter-active, .slide-bio-leave-active { transition: all 0.3s ease; }
.slide-bio-enter-from { opacity: 0; transform: translateY(8px); }
.slide-bio-leave-to  { opacity: 0; transform: translateY(-8px); }

/* ===== Buttons ===== */
.actions {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.btn-primary, .btn-secondary, .btn-ghost {
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  font-weight: 500;
  border: none;
  border-radius: 12px;
  padding: 10px 18px;
  cursor: pointer;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  gap: 7px;
}
.btn-primary svg, .btn-secondary svg, .btn-ghost svg { width: 16px; height: 16px; flex-shrink: 0; }
.btn-primary {
  background: linear-gradient(135deg, #7c3aed, #6d28d9);
  color: #fff;
  box-shadow: 0 4px 16px rgba(124,58,237,0.35);
}
.btn-primary:hover { transform: translateY(-1px); box-shadow: 0 6px 24px rgba(124,58,237,0.5); }
.btn-primary:active { transform: translateY(1px); }

.btn-secondary {
  background: rgba(14,165,233,0.12);
  color: #38bdf8;
  border: 1px solid rgba(14,165,233,0.2);
}
.btn-secondary:hover { background: rgba(14,165,233,0.2); transform: translateY(-1px); }

.btn-ghost {
  background: transparent;
  color: #64748b;
  padding: 6px 12px;
}
.btn-ghost:hover { color: #94a3b8; background: rgba(255,255,255,0.05); }

.btn-sm { font-size: 12px; padding: 6px 12px; align-self: flex-end; }

/* ===== Contact ===== */
.fade-slide-enter-active, .fade-slide-leave-active { transition: all 0.35s ease; }
.fade-slide-enter-from { opacity: 0; transform: translateY(-10px); }
.fade-slide-leave-to  { opacity: 0; transform: translateY(-10px); }

.contact-box {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-bottom: 24px;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 10px;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 12px;
  padding: 10px 12px;
  text-decoration: none;
  color: inherit;
  transition: all 0.2s;
}
.contact-item:hover {
  background: rgba(124,58,237,0.1);
  border-color: rgba(124,58,237,0.3);
  transform: translateY(-1px);
}
.c-icon {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  color: #a78bfa;
  display: flex;
  align-items: center;
}
.c-icon svg { width: 20px; height: 20px; }
.c-info { display: flex; flex-direction: column; gap: 1px; min-width: 0; }
.c-info strong { font-size: 11px; color: #64748b; font-weight: 500; }
.c-info span { font-size: 12px; color: #e2e8f0; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

/* ===== Skills ===== */
.section { margin-top: 24px; }
.section-title {
  font-family: 'Syne', sans-serif;
  font-size: 14px;
  font-weight: 700;
  color: #e2e8f0;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  margin-bottom: 14px;
  display: flex;
  align-items: center;
  gap: 8px;
}
.section-icon { width: 16px; height: 16px; color: #a78bfa; flex-shrink: 0; }

.about-icon {
  flex-shrink: 0;
  margin-top: 1px;
  width: 20px;
  height: 20px;
  color: #a78bfa;
  display: flex;
  align-items: center;
}
.about-icon svg { width: 20px; height: 20px; }

.skills {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}
.skill {
  background: rgba(124,58,237,0.12);
  color: #a78bfa;
  border: 1px solid rgba(124,58,237,0.25);
  padding: 6px 14px;
  border-radius: 99px;
  font-size: 12px;
  font-weight: 500;
  animation: pop-in 0.4s both;
  transition: all 0.2s;
  cursor: default;
}
.skill:hover {
  background: rgba(124,58,237,0.25);
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(124,58,237,0.3);
}
@keyframes pop-in {
  from { opacity: 0; transform: scale(0.7); }
  to   { opacity: 1; transform: scale(1); }
}

/* ===== Footer ===== */
.footer {
  margin-top: 28px;
  padding-top: 20px;
  border-top: 1px solid rgba(255,255,255,0.06);
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.visit-counter {
  display: flex;
  align-items: baseline;
  gap: 8px;
}
.visit-label { font-size: 12px; color: #64748b; }
.visit-number {
  font-family: 'Syne', sans-serif;
  font-size: 28px;
  font-weight: 800;
  color: #f8fafc;
  line-height: 1;
}

/* ===== Back Face ===== */
.btn-back {
  background: transparent;
  border: 1px solid rgba(255,255,255,0.1);
  border-radius: 10px;
  color: #94a3b8;
  padding: 8px 14px;
  font-size: 13px;
  cursor: pointer;
  margin-bottom: 24px;
  font-family: 'DM Sans', sans-serif;
  transition: all 0.2s;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}
.btn-back svg { width: 16px; height: 16px; }
.btn-back:hover { background: rgba(255,255,255,0.06); color: #e2e8f0; }

.back-title {
  font-family: 'Syne', sans-serif;
  font-size: 16px;
  font-weight: 700;
  color: #e2e8f0;
  margin-bottom: 16px;
  display: flex;
  align-items: center;
  gap: 8px;
}
.back-title svg { width: 16px; height: 16px; color: #a78bfa; }
.mt { margin-top: 28px; }

.about-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.about-list li {
  display: flex;
  gap: 14px;
  align-items: flex-start;
}
.about-icon { font-size: 20px; margin-top: 1px; }
.about-list strong { font-size: 12px; color: #94a3b8; text-transform: uppercase; letter-spacing: 0.05em; display: block; margin-bottom: 2px; }
.about-list p { font-size: 14px; color: #cbd5e1; line-height: 1.5; }

.projects {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 12px;
}
.project-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 16px;
  padding: 16px;
  position: relative;
  overflow: hidden;
  animation: pop-in 0.4s both;
  transition: all 0.25s;
}
.project-card:hover {
  border-color: rgba(124,58,237,0.3);
  background: rgba(124,58,237,0.06);
  transform: translateY(-2px);
}
.project-number {
  font-family: 'Syne', sans-serif;
  font-size: 32px;
  font-weight: 800;
  color: rgba(255,255,255,0.04);
  position: absolute;
  top: 8px; right: 12px;
  line-height: 1;
  pointer-events: none;
}
.project-card h3 {
  font-family: 'Syne', sans-serif;
  font-size: 13px;
  font-weight: 700;
  color: #e2e8f0;
  margin-bottom: 6px;
}
.project-card p {
  font-size: 12px;
  color: #94a3b8;
  line-height: 1.55;
}

/* ===== Confetti ===== */
.confetti-container {
  position: fixed;
  top: 0; left: 0; right: 0;
  pointer-events: none;
  z-index: 99;
}
.confetti-piece {
  position: absolute;
  top: -10px;
  animation: fall linear both;
}
@keyframes fall {
  to { transform: translateY(100vh) rotate(720deg); opacity: 0; }
}

/* ===== Responsive ===== */
@media (max-width: 600px) {
  .card-face { padding: 24px; }
  .header { flex-direction: column; align-items: center; text-align: center; }
  .location { justify-content: center; }
  .contact-box { grid-template-columns: 1fr; }
  .actions { justify-content: center; }
  .footer { flex-direction: column; gap: 12px; align-items: flex-start; }
}
</style>
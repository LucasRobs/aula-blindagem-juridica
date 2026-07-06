<script setup>
import { ref, onMounted } from 'vue'

// >>> TROQUE AQUI pelo link do grupo silencioso do WhatsApp <<<
const link = ref('#')

const tags = [
  'Aula Gratuita',
  'Blindagem Jurídica',
  'Ao Vivo',
  'Prevenção',
  'Governança',
  'Patrimônio Protegido'
]

onMounted(() => {
  const io = new IntersectionObserver(
    (entries) =>
      entries.forEach((e) => {
        if (e.isIntersecting) {
          e.target.classList.add('is-visible')
          io.unobserve(e.target)
        }
      }),
    { threshold: 0.15 }
  )
  document.querySelectorAll('.reveal').forEach((el) => io.observe(el))
})
</script>

<template>
  <!-- ===== 1. HERO ===== -->
  <section class="hero">
    <div class="container">
      <span class="badge reveal"><span class="dot"></span>Exclusivo para líderes e administradores de igrejas</span>

      <div class="wordmark reveal d1">
        <div class="mark">Blindagem <span>Jurídica</span></div>
        <div class="rule">para igrejas</div>
      </div>

      <h1 class="reveal d2">
        Como implantar o <em>Método de Blindagem Jurídica para Igrejas</em> e proteger completamente sua instituição contra multas, irregularidades e problemas legais.
      </h1>

      <p class="lead reveal d3">
        Na próxima <strong>quarta-feira, às 12h</strong>, vou revelar ao vivo os erros jurídicos que quase ninguém percebe — e o modelo preventivo que protege o patrimônio, as licenças e a administração da sua igreja, mesmo que ela já tenha CNPJ e estatuto registrado.
      </p>

      <p class="instruction reveal d4">Toque no botão abaixo e entre no grupo silencioso da aula.</p>

      <a class="cta reveal d4" :href="link" target="_blank" rel="noopener">
        Quero blindar minha igreja <span class="arrow">→</span>
      </a>

      <p class="micro reveal d5">
        Não precisa deixar e-mail. Não precisa preencher formulário. O botão leva direto para o grupo silencioso, onde sua inscrição é confirmada e você recebe o link da aula.
      </p>
    </div>
  </section>

  <!-- ===== 2. MARQUEE ===== -->
  <div class="marquee" aria-hidden="true">
    <div class="track">
      <template v-for="n in 4" :key="n">
        <span class="item" v-for="tag in tags" :key="n + tag">{{ tag }}</span>
      </template>
    </div>
  </div>

  <!-- ===== 3. CTA FINAL ===== -->
  <section class="closing">
    <div class="container">
      <p class="label reveal">Aula Gratuita · Ao Vivo</p>

      <h2 class="reveal d1">
        Quarta-feira agora, ao meio-dia, eu vou abrir na prática como funciona a blindagem jurídica da sua igreja.
      </h2>

      <p class="sub reveal d2">
        Aula 100% gratuita mostrando por que <strong>CNPJ e estatuto não garantem regularidade</strong> — e como organizar toda a estrutura jurídica da instituição de forma preventiva, antes que as exigências legais virem multas e problemas. Vagas limitadas. Ao vivo. Sem replay garantido.
      </p>

      <a class="cta reveal d3" :href="link" target="_blank" rel="noopener">
        Entrar no grupo e garantir minha vaga <span class="arrow">→</span>
      </a>

      <p class="micro reveal d4">Vagas limitadas <span>·</span> Ao vivo <span>·</span> Quarta-feira, às 12h</p>
    </div>
  </section>

  <!-- ===== 4. FOOTER ===== -->
  <footer>
    © 2026 Blindagem Jurídica para Igrejas · Todos os direitos reservados.
  </footer>
</template>

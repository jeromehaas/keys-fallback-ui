<!-- SCRIPT-->
<script setup>

// IMPORTS
import 'material-symbols';
import { ref, onMounted } from 'vue';
import { gsap } from 'gsap';

// CONTACT-INFOS
const firstname = 'Noreen';
const mobileNumber = '+41 79 361 24 45';

// REFS
const headingRef = ref(null)
const textRef = ref(null)
const buttonRef = ref(null)
const languageSwitcherRef = ref(null)
const currentLanguage = ref('en');

// STATE
const otherLanguagesAreVisible = ref(false);

// LANGUAGES
const languages = {
  en: { id: 'en', label: 'English' },
  de: { id: 'de', label: 'Deutsch' },
  it: { id: 'it', label: 'Italiano' },
  fr: { id: 'fr', label: 'French' },
  es: { id: 'es', label: 'Espanol' },
  zh: { id: 'zh', label: '中文' },
};

// ON LANGUAGE-TOGGLE
const onLanguageToggle = (language) => {
  currentLanguage.value = languages[language].id;
  otherLanguagesAreVisible.value = false;
};

// SHOW OTHER LANGUAGES
const showOtherLanguages = () => {
  otherLanguagesAreVisible.value = true;
};

onMounted(() => {
  const tl = gsap.timeline({
    defaults: {
      duration: 0.5,
      ease: 'power1.out',
    },
  })

  // TIMELINE
  tl.to(headingRef.value, { opacity: 1, top: 0 })
    .to(textRef.value, { opacity: 1, top: 0 })
    .to(buttonRef.value, { opacity: 1, top: 0 })
    .to(languageSwitcherRef.value, { opacity: 1, top: 32 })
})

</script>

<!-- TEMPLATE -->
<template>
  <div class="keys-fallback">
    <div class="keys-fallback__language-switcher animation--fade-in-revert" ref="languageSwitcherRef">
      <div class="keys-fallback__language-switcher-container"></div>
      <div class="keys-fallback__current-language cursor--pointer" @click="showOtherLanguages">
        <span class="keys-fallback__current-language-icon material-icons-outlined">language</span>
        <p class="keys-fallback__current-language-label paragraph paragraph--small">{{ languages[currentLanguage].label }}</p>
      </div>
      <div class="keys-fallback__other-languages cursor--pointer" v-if="otherLanguagesAreVisible">
        <p class="keys-fallback__other-language-label paragraph paragraph--small" v-for="(language) in languages" @click="onLanguageToggle(language.id)">{{ language.label }}</p>
      </div>
    </div>
    <div class="keys-fallback__container">
      <span class="keys-fallback__header-wrapper animation--fade-in" ref="headingRef">
        <h1 class="keys-fallback__heading heading heading--h1" v-if="currentLanguage === 'en'">This keys belong to <span class="keys-fallback__heading--animated-word">{{ firstname }}</span>.</h1>
        <h1 class="keys-fallback__heading heading heading--h1" v-if="currentLanguage === 'de'">Diese Schlüssel gehören <span class="keys-fallback__heading--animated-word">{{ firstname }}</span>.</h1>
        <h1 class="keys-fallback__heading heading heading--h1" v-if="currentLanguage === 'it'">Queste chiavi appartengono a <span class="keys-fallback__heading--animated-word">{{ firstname }}</span>.</h1>
        <h1 class="keys-fallback__heading heading heading--h1" v-if="currentLanguage === 'fr'">Ces clés appartiennent à<span class="keys-fallback__heading--animated-word">{{ firstname }}</span>.</h1>
				<h1 class="keys-fallback__heading heading heading--h1" v-if="currentLanguage === 'es'">Estas llaves pertenecen a <span class="keys-fallback__heading--animated-word">{{ firstname }}</span>.</h1>
				<h1 class="keys-fallback__heading heading heading--h1" v-if="currentLanguage === 'zh'">这些钥匙属于 <span class="keys-fallback__heading--animated-word">{{ firstname }}</span>。</h1>
      </span>
      <span class="keys-fallback__text-wrapper animation--fade-in" ref="textRef">
        <p class="keys-fallback__text paragraph" v-if="currentLanguage === 'en'">You found my keys! Thank you for picking them up. I’d be very grateful if you could call me - to let me know where I can pick them up. Thanks again!</p>
        <p class="keys-fallback__text paragraph" v-if="currentLanguage === 'de'">Du hast meine Schlüssel gefunden! Vielen Dank, dass du sie aufgehoben hast. Ich wäre dir sehr dankbar, wenn du mich anrufen könntest, um mir mitzuteilen, wo ich sie abholen kann. Nochmals vielen Dank!</p>
        <p class="keys-fallback__text paragraph" v-if="currentLanguage === 'it'">Hai trovato le mie chiavi! Grazie per averle raccolte. Ti sarei molto grato se potessi chiamarmi per farmi sapere dove posso recuperarle. Grazie ancora!</p>
        <p class="keys-fallback__text paragraph" v-if="currentLanguage === 'fr'">Vous avez trouvé mes clés! Merci de les avoir ramassées. Je vous serais très reconnaissant·e si vous pouviez m’appeler pour me dire où je peux les récupérer. Merci encore!</p>
				<p class="keys-fallback__text paragraph" v-if="currentLanguage === 'es'">¡Has encontrado mis llaves! Muchas gracias por recogerlas. Te agradecería mucho si pudieras llamarme para avisarme dónde podría recogerlas. ¡Gracias de nuevo!</p>
  			<p class="keys-fallback__text paragraph" v-if="currentLanguage === 'zh'">你找到了我的钥匙！感谢你帮我捡起来。如果你能打电话告诉我在哪里可以取回它们，我会非常感激。再次感谢！</p>
      </span>
      <span class="keys-fallback__button-wrapper animation--fade-in" ref="buttonRef">
        <a class="keys-fallback__button cursor--pointer" :href="`tel:${mobileNumber.replace(/\s+/g, '')}`">
          <span class="keys-fallback__button-icon material-symbols-outlined">phone</span>
          <span class="keys-fallback__button-label">{{ mobileNumber }}</span>
        </a>
      </span>
    </div>
  </div>
</template>

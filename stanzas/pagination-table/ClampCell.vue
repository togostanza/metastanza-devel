<!-- eslint-disable vue/no-mutating-props */ -->
<!-- eslint-disable vue/no-v-html -->
<template>
  <span :data-is-clamp="isClamp"></span>
  <template v-if="lineClamp">
    <!-- <input :id="id" type="checkbox" :name="id" class="lineClampOn" /> -->
    <label
      v-if="unescape"
      :style="lineClamp ? `-webkit-line-clamp: ${lineClamp}` : null"
      :class="['label', 'lineClampOn']"
      @click="toggleClamp"
      v-html="value"
    ></label>
    <label
      v-else
      :style="lineClamp ? `-webkit-line-clamp: ${lineClamp}` : null"
      :class="['label', 'lineClampOn']"
      @click="toggleClamp"
    >
      {{ value }}
    </label>
  </template>
  <template v-else>
    <!-- <input
      :id="id"
      :value="charClampOn"
      type="checkbox"
      :name="id"
      class="charClampOn"
      @change="$emit('toggleCharClampOn')"
    /> -->
    <!-- Clicking the text does not toggle it: in a link it opens the link.
         The toggle button of the row (.clamp-toggle-button in app.vue)
         shows all the text, in all columns. -->
    <!-- HTML cannot be cut in the middle of a tag, so a clamped HTML cell
         shows the cut text without the HTML. Opened, it shows the HTML. -->
    <span
      v-if="unescape && !isCharClamped"
      class="label charClampOn"
      v-html="value"
    ></span>
    <span v-else class="label charClampOn">{{
      isCharClamped ? `${chars.slice(0, charClamp).join("")}…` : text
    }}</span>
  </template>
</template>

<script>
import { defineComponent, ref, computed } from "vue";

export default defineComponent({
  props: {
    // id: {
    //   type: String,
    //   default: null,
    // },
    unescape: {
      type: Boolean,
      default: false,
    },
    lineClamp: {
      type: Number,
      default: null,
    },
    charClamp: {
      type: Number,
      default: null,
    },
    charClampOn: {
      type: Boolean,
      default: false,
    },
    // A number column without sprintf gives a number
    value: {
      type: [String, Number],
      default: null,
    },
  },
  setup(props) {
    const isClamp = ref(true);
    // The text to count and cut (in an HTML cell, the text without the tags)
    const text = computed(() => {
      const raw = String(props.value ?? "");
      return props.unescape ? htmlToText(raw) : raw;
    });
    // Count and cut by the characters people see, not by UTF-16 units,
    // so that an emoji is not cut in the middle
    const chars = computed(() => splitIntoCharacters(text.value));
    const isCharClamped = computed(
      () =>
        props.charClampOn &&
        chars.value !== null &&
        chars.value.length > props.charClamp
    );
    const toggleClamp = () => (isClamp.value = !isClamp.value);
    return { isClamp, text, chars, isCharClamped, toggleClamp };
  },
});

// Intl.Segmenter keeps a character made of many code points together
// (emoji with ZWJ or skin tone, flags, letters with accents).
const graphemeSegmenter =
  typeof Intl !== "undefined" && Intl.Segmenter
    ? new Intl.Segmenter(undefined, { granularity: "grapheme" })
    : null;

// Returns null when the browser has no Intl.Segmenter (old browsers).
// Then the text is not cut: splitting by code points (Array.from)
function splitIntoCharacters(text) {
  if (!graphemeSegmenter) {
    return null;
  }
  return Array.from(graphemeSegmenter.segment(text), ({ segment }) => segment);
}

// Tags that start a new line on the page
const LINE_BREAK_TAGS = "br, p, div, li, tr, td, th, h1, h2, h3, h4, h5, h6";

// DOMParser does not run scripts or load images, so this is safe
function htmlToText(html) {
  const { body } = new DOMParser().parseFromString(html, "text/html");
  // Their text is not shown on the page
  body
    .querySelectorAll("script, style, template")
    .forEach((element) => element.remove());
  // Keep words apart: "A<br>B" is "A B", not "AB"
  body
    .querySelectorAll(LINE_BREAK_TAGS)
    .forEach((element) => element.after(" "));
  // The page shows a row of spaces and line breaks as one space
  return body.textContent.replace(/\s+/g, " ").trim();
}
</script>

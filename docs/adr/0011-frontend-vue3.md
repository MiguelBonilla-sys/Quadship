# ADR-0011: Frontend Vue 3 embebido en el binario
**Estado:** Aceptada · **Fecha:** 2026-10-07

## Decisión
Vue 3 (Composition API, `<script setup lang="ts">`), Vite, TypeScript strict, Pinia, Vue Router, PrimeVue unstyled + Tailwind y un cliente `openapi-fetch` generado desde el OpenAPI. El build (`web/dist`) se embebe con rust-embed. Se usa pnpm.

## Consecuencias
+ API de Vue estable desde 2020 y bajo churn.
+ Los tipos de la API se regeneran desde el backend, sin drift.
− Dos toolchains (cargo + pnpm) en CI.

## Alternativas descartadas
SvelteKit (el cambio de modelo con runes en Svelte 5); React (más churn y más "glue"); Leptos (ecosistema pre-1.0).

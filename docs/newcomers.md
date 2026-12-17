---
title: Information for Newcomers | Multi-Users in Middle-earth
head:
  - - meta
    - name: robots
      content: noindex
---

<script setup>
import { onMounted } from 'vue'
import { withBase } from 'vitepress'

const target = withBase('/resources/newcomers')

onMounted(() => {
  window.location.replace(target + window.location.search + window.location.hash)
})
</script>

<p>If you are not redirected automatically, please visit the <a :href="target">newcomers page</a>.</p>

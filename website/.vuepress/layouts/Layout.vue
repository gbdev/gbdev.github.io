<script setup>
import ParentLayout from '@vuepress/theme-default/layouts/Layout.vue'
</script>

<template>
  <ParentLayout>
    <template #page-bottom>
      <div class="my-footer">
        <hr>
        <a href="/privacypolicy.html">Privacy Policy </a> - 
        <a href="/donate.html#sponsoring">Sponsors </a><br>
        <a href="https://incube8games.com/" target="_blank" alt="Incube8 Games - Physical Retro Gaming Publisher"><img alt="Incube8 Games - Physical Retro Gaming Publisher" class="sponsor_logo incube8" src="../public/images/Incube8-Games-Logo.png"/></a>
        <a href="https://osuosl.org" target="_blank"><img alt="Oregon State University Open Source Lab" class="osl-badge" src="../public/images/osuosl-logo-white.png"/></a>
      </div>
    </template>
  </ParentLayout>
</template>

<style lang="css">
.my-footer {
  font-size: 0.75rem;
  text-align: center;
  padding-top: 20px;
}
.sponsor_logo {
  padding-top: 10px;
  padding-left: 15px;
  height: 35px;
}
html[data-theme='dark'] .incube8 {
  /* Turn the whole logo white */
  filter: brightness(0) invert(1);
}
.sponsor_logo, .osl-badge {
  vertical-align: middle;
}
.osl-badge {
  /* The image has transparent margins, the visible logo is about half as tall */
  height: 65px;
  /* The logo is white: turn it black on the light theme */
  filter: brightness(0);
}
html[data-theme='dark'] .osl-badge {
  filter: none;
}
</style>

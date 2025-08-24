<template>
  <nav class="navbar">
    <router-link to="/" class="nav-link" active-class="active-link"> Home </router-link>
    <router-link to="/about" class="nav-link" active-class="active-link"
      >About</router-link
    >
    <router-link to="/services" class="nav-link" active-class="active-link"
      >Services</router-link
    >
     <router-link to="/register" class="nav-link" active-class="active-link"
      >Register</router-link
    >
  </nav>
</template>

<script>
export default {
  name: "Navbar",
};
</script>

<style scoped>
.navbar {
  display: flex;
  justify-content: center;
  gap: 20px;
  padding: 20px;
  background-color: #333;
}

/* Normal links */
.nav-link {
  color: white;
  text-decoration: none !important; /* force remove underline */
  font-size: 18px;
  transition: 0.3s;
}

.nav-link:hover {
  color: yellow;
  text-decoration: none !important; /* added !important for stronger override */
}

/* Active link */
.active-link {
  color: yellow;
  font-weight: bold;
  /* removed border-bottom to eliminate underline effect */
  text-decoration: none !important;
}
</style>

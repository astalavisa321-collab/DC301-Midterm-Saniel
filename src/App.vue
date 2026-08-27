<template>
  <div>
    <nav>
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/Products">Products</RouterLink>
      <RouterLink to="/Orders">Orders</RouterLink>
      <RouterLink to="/Basket">Basket</RouterLink>

    </nav>
    <br>
    <RouterView/>
  </div>
</template>
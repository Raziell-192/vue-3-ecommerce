# vue-3-ecommerce

Tienda online.

## Entities

### Product
- id
- name
- description
- price
- image

### Category
- cat
- name
- description

### Cart
- products: `[{productId: 1, quantity: 3}, {productId: 7, quantity: 5}]`

## Components

### ProductCard

## Pages
- `/` -> Todos los productos
- `/cart` -> Ver el carrito de compras
- `/category/5` -> Productos sólo de la categoría

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

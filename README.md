# Node Render Demo

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

API Express minimaliste, prete a etre deployee sur [Render](https://render.com).

## Lancer en local

```bash
npm install
npm start
# http://localhost:3000
```

Le port vient de la variable `PORT` (3000 par defaut). Le serveur ecoute sur `0.0.0.0`, comme Render l'exige.

## Deployer sur Render

1. New > Web Service, puis choisir ce depot.
2. Build command : `npm install`
3. Start command : `npm start`

Chaque push sur `main` redeploie le service.

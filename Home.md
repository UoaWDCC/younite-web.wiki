# WDCC Younite Wiki

Hey, welcome onboard!

[Deployment](https://younite.wdcc.co.nz/)

## Getting Started

> You will need node version 18.17.0 and git (any version).
> - If you have [nvm](https://www.freecodecamp.org/news/node-version-manager-nvm-install-guide/), type the command `nvm use 18.17.0` and check the node version with `node -v`
> - If this is your first time using [git](https://git-scm.com/downloads), you may want to check out [Getting-Started-First-Time-Git-Setup](https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup)

### First-Time Setup
1. `git clone https://github.com/UoaWDCC/younite-web.git`
2. `cd younite-web`
3. Make sure your node version is **18.17.0**
4. `npm run setup` (= npm install in all three folders)
5. Copy the provided .env files (resources channel on Discord) into the `next` and `strapi` folders respectively.

### Running The Application Locally
6. `cd strapi` and `npm run dev`
7. **In a new terminal**, `cd next` and `npm run dev`  
Steps 6 & 7 start up the Next.JS app and Strapi CMS - you can access them through the links printed in the console.

### Setting Up Strapi
You'll need to populate the Strapi CMS (database) in order for the Next app to load. Sorry, this step's a little tedious.

8. Log in to the admin dashboard (credentials in the strapi .env file)
<img src="https://github.com/user-attachments/assets/5308a142-8354-4fa3-a35f-f48fb607a78b" width=600 />

9. Head to the content manager tab and fill everything out. It can be gibberish - the data is stored locally on your machine and everyone has a different copy of the data for testing.
<img src="https://github.com/user-attachments/assets/2c19180f-a8f6-43ef-acc6-41f9bb64b37d" width=600 />

10. Save AND publish each page.

This is what the home page of the Next app looks like after populating Strapi.  
<img src="https://github.com/user-attachments/assets/5a96c2da-aa41-4cf7-a025-10a5dcebdb56" width=600 />

## 2024 Team

- Yvonne Liew (Project Manager)
- Nate Williamson (Tech Lead)
- Belle Yong Shi Hui
- Chloe Zosima Lubang Chutuape
- Eileen Qiu
- Hayley Sharpe
- Jessica Zeng
- Krish Masanam
- Tiaria Wilson
- Deiza Talreja
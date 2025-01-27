Welcome to the nextjs_Reference wiki!

# Agenda of this wiki
As a backend developer, I am now venturing into new technologies, starting with Next.js. This wiki serves as a written guide or reference for my learning journey and for anyone who may want a quick refresher on key concepts and code snippets.

The purpose of this repository is to document my progress in learning Next.js and provide a well-organized resource for others. I’ve divided the repository into multiple branches, each focusing on specific portions of the code. This way, you can easily explore the parts you’re most interested in without going through everything at once.

If I ever stop updating this repository, I’ll commit a "final" branch to indicate where I left off. However, I plan to keep coming back to this project, adding new features and projects over time. My goal is to create a resource that covers various Next.js features—whether they’re easy, intermediate, or challenging—so you don’t need to memorize the code but can always refer back to it.

Please note that this wiki won’t explain every line of code in detail. Instead, it will provide a brief overview of installation, setup, and key concepts, enabling you to get up and running quickly.

## Branch: initialization
This is the very first step of working on any Next.js project. I refer to the [Next.js official documentation](https://nextjs.org/docs/app/getting-started/installation) and follow the installation step. You can choose to work with a specific version or the latest version.

The command to install a specific version is:
```
npx create-next-app@your_version 
```
The command to install the latest version is:
```
npx create-next-app@latest
```
For the specific setup of this project, I went with the following options:
```
typescript: yes
eslint: no
tailwind css : yes
src directory : yes
app router : yes
import alias : no
```
You can choose to follow this setup or modify it based on your preferences.

I tested the file-based routing system by adding an about route. To create a route in the file-based routing system, you simply need to:

- Create a folder inside the app directory with the name you want to give the route.
- Inside that folder, add a file named page.tsx.
This setup should work out of the box.
 ## Branch: authenticationWithClerk
Here we start with authentication using Clerk. The process was fairly straightforward.

Head over to the [Clerk Dashboard](https://dashboard.clerk.com/) and create a new project. Add the authentication options you want to include. For this project, I’ve added email, Google, and Twitch, but you can customize it by adding more or fewer options based on your requirements. Once done, create the project.

After creating the project, you’ll be prompted to select the framework you’d like to use. In our case, choose Next.js. Then, follow the steps provided in the Clerk documentation.

For simplicity, I’m not including the documentation steps here, but you can refer directly to the official guide for detailed instructions.
All I did different from the document is in the last step adding the signin button to the app/page.tsx file instead of layout.tsx

## Branch: shadcnAndDarkMode
Here I've implemented the dark mode. I installed shadcn following their [documentation for nextjs](https://ui.shadcn.com/docs/installation/next) and added componensts as I needed.
to implement the dark mode I installed the
```
npm install next-themes
```
you can follow the steps [here](https://ui.shadcn.com/docs/dark-mode/next)
one thing I change is instead of writting the toggle mode button code from the docs I wrote my own (from the tutorial I'm following)
you can find the code for that [src/components/ModelToggle.tsx](https://github.com/siamliam12/nextjs_Reference/blob/shadcnAndDarkmode/socialapp/src/components/ModeToggle.tsx)






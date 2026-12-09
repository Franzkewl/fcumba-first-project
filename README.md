# Midterm Assignment No. 4
## Dynamic Routes, Loading and Error
### Franz Martin Cumba

### 1. Why do we await params in Next.js 16?

We use await params because Next.js 16 handles route parameters asynchronously. Awaiting params allows us to access the slug before searching for the requested project.

### 2. When does loading.tsx show, and when does error.tsx show?

The loading.tsx file appears while the page is waiting for its content to load. The error.tsx file appears when an error happens while rendering the page.

### 3. Why must error.tsx start with "use client"?

It must start with "use client" because error boundaries need client-side functionality. This allows users to interact with elements such as the Try Again button.


# Performance Task 2: Searchable Projects Page

**Framework:** Next.js  
**Student:** Franz Martin Cumba 
**Term:** Midterm

## 1. Which of your files are Client Components, and why?

My search component and favorite button are Client Components because they contain interactive features. The search component tracks the text entered by the user, while the favorite button tracks whether a project has been favorited. My error boundary is also a Client Component.

## 2. Why is your `/projects` page not a Client Component?

The Projects page does not require interactive browser functionality. It can load the project information on the server and provide that information to the search component.

## 3. How does the list get from the server page to the search box?

The server page passes the project data to the search component using props. The search component uses the received array to display only the projects that match the search keyword.
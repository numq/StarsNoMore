<h1 align="center">Stars No More</h1>

<p align="center"><img src="./media/preview.png" alt="preview"></p>

<p align="center">An application for getting a summary of statistics and traffic of a user's GitHub repositories</p>

## Usage

> [!NOTE]
> Data is only available for repositories of type `owner`

- Download latest release and install the application or clone the repository and build the project
- Create a GitHub token with read-only access to public repositories
- Use credentials via in-app input or in a credentials.json file in the following format:
  `{"name":"name","token":"token"}`

## Features

> [!NOTE]
> The application was designed using the [Reduce & Conquer](https://github.com/numq/reduce-and-conquer) architectural
> pattern

- Dashboard with information about the last 30 pushed repositories
- Information about traffic growth over the last two weeks (last week relative to the penultimate)
- Right-click to open the context menu and refresh the dashboard
- Sorting by criteria: `name`, `stargazers`, `forks`, `clones`, `cloners`, `views`, `visitors`

___

<p align="center">
  <a href="https://numq.github.io/support">
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=112x112&data=https://numq.github.io/support&bgcolor=1a1b26&color=7aa2f7" 
         width="112" 
         height="112" 
         style="border-radius: 4px;" 
         alt="QR code">
  </a>
  <br>
  <a href="https://numq.github.io/support" style="text-decoration: none;">
    <code><font color="#bb9af7">numq.github.io/support</font></code>
  </a>
</p>
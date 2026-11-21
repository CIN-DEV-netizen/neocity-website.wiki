# Boilerplate & absolute necesitites

## head
**HTML**
```HTML
<!DOCTYPE html>
<html lang="en">
<head>
    <link rel="stylesheet" href="stylesheets/global.css">
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Title here</title>
</head>
```
**CSS**
```CSS
@import url('https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100..900;1,100..900&display=swap');

body {
    font-size: 17px;
    font-family: 'roboto', sans-serif;
    background-color: #0F3D20;
    color: #f5f5dc;
    margin: 0px;
}
```
> body section is considered the head in this aspect as it just sets basics

## Page Organization

### Horizontal Organizer
**HTML**
```HTML
<div class="organizer-h">...</div>
```
**CSS**
```CSS
.organizer-h {
    display: flex;
    flex-direction: row;
}
```

## header

**HTML**
```HTML
<div id="header">
        <div id="title">openGlade:\\page_path</div>
    </div>
```

**CSS**
```CSS
#header {
    background-color: #1A5E35;
    padding: 10px;
    border-style: groove;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
}

#header #title {
    background-color: #2D8653;
    padding: 10px;
    border-style: groove;
    border-radius: 25px;
}
```

## Body
> Note: need horizontal organizer (`<div class="organizer-h">...</div>`) to wrap all inner contents (underneath header) for flexbox organization

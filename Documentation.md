## 0. Table of content

- Public functions:
    - [Constructor](#11-constructor)
    - [set_progress](#12-set_progress)
    - [set_icon](#13-set_icon)
    - [set_title](#14-set_title)
    - [set_description](#15-set_description)
    - [center_window](#16-center_window)
    - [close](#17-close)
- Private function:
    - [__update__](#21-__update__)

## 1 Public functions
### 1.1 Constructor
```python
    def __init__(self, win_title, title, description, icon_path=None):
```
**Description:**

It inits the window and its components.

**Arguments:**
- `win_title {str}`: Title of the window,
- `title {str}`: Title of the progress,
- `description {str}`: Description of the progress,

**Keyword Arguments:**
- `icon_path {str}`: The path of the icon : it can be either relative or absolute (default: {'none'}).

***

### 1.2 set_progress
```python
    def set_progress(self, progress, title='', description=''):
```
**Description:**

It changes the information of the progress window :
- Progress : 0<x<100,
- Title : if "" then it won't change,
- Description : if "" then it won't change.

**Arguments:**
- `progress {int}`: Progression in % (between 0 and 100 included).

**Keyword Arguments:**
- `title {str}`: Title of the progress (default: {''})
- `description {str}`: Description of the progress (default: {''})

***

### 1.3 set_icon
```python
    def set_icon(self, icon_path):
```

**Description:**

It changes the window icon.

**Arguments:**
- `icon_path {str}`: The path of the icon : it can be either relative or absolute (default: {'none'}).

***

### 1.4 set_title
```python
    def set_title(self, title):
```

**Description:**

It changes the progress title.

**Arguments:**
- `description {str}`: The new title.

***

### 1.5 set_description
```python
    def set_description(self, description):
```

**Description:**

It changes the progress description.

**Arguments:**
- `description {str}`: The new description.

***

### 1.6 center_window
```python
    def center_window(self):
```

**Description:**

It centers the window.

***

### 1.7 close
```python
    def close(self):
```

**Description:**

It closes the window.

## 2. Private function
### 2.1 __update__
```python
    def __update__(self):
```

**Description:**

It updates the window.
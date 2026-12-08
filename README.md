# PicSearcher

PicSearcher is a web-based application built using Flask and TailwindCSS. This project allows users to search for images based on keywords.
Refer to the [Installation](#installation) section for instructions on how to set up the project on your local machine.

## Features

- Search for images using keywords
- Search for images using **natural language**
- Responsive design with TailwindCSS
- Simple and intuitive user interface
- Like and save images to a collection
- View saved images in the gallery

## Pages (Outdated)
Login:
<img src='assets/login.png'>
Main page:
<img src='assets/main_page.png'>
Search results:
<img src='assets/search_results.png'>
Gallery:
<img src='assets/galleries.png'>
Into gallery:
<img src='assets/gallery_pics.png'>
Card hovering:
<img src='assets/card_focus.png'>

## Technologies Used

- Flask: A lightweight WSGI web application framework in Python
- TailwindCSS: A utility-first CSS framework for rapid UI development
- PostgreSQL 18: Relational database with the pgvector extension for embeddings

## Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/yourusername/PicSearcher.git
    cd PicSearcher
    ```
    Also require a local PostgreSQL server with pgvector installed.

2. Configure TailwindCSS, following the instructions in the [TailwindCSS documentation](https://tailwindcss.com/docs/installation)
    ```bash
    npm install
    npm run build
    ```

3. Install the required packages and configure database:
    ```bash
    pip install -r requirements.txt
    psql -d postgres -c "CREATE ROLE picsearcher LOGIN PASSWORD 'password';"
    psql -d postgres -c "CREATE DATABASE picsearcher OWNER picsearcher;"
    psql -d picsearcher -c "CREATE EXTENSION vector;"
    psql -U picsearcher -d picsearcher -f images.sql
    ```

4. Import images, tags and galleries:
    ```bash
    python tools/img_setter/picture_tags_setter.py datas/pixabay_images
    ```
    To also generate CLIP embeddings for semantic search:
    ```bash
    export OPENCLIP_PRETRAINED=/path/to/vit_b_16_plus_240-laion400m_e32-699c4b84.pt
    python tools/img_setter/picture_tags_setter.py datas/pixabay_images --with-embeddings
    ```

5. Create a login user:
    ```bash
    python tools/create_user.py --username admin
    ```

6. Run the Flask application:
    ```bash
    python app.py
    ```

7. Open your browser and navigate to `http://127.0.0.1:12000`

## Usage

1. Enter a keyword in the search bar.
2. Click the search button to retrieve images related to the keyword.
3. Browse through the search results.


## Contributing

Contributions are welcome! Please fork the repository and create a pull request with your changes.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

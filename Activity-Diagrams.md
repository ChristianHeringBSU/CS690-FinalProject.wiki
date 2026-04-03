Activity diagrams are arranged in a hierarchy according to the design of the application's menu system. They do not follow the use cases in the wiki, as doing so would create large amounts of duplication. Here's how each of the use cases map to the menu system:

* use case 1: shopping
    * main menu
        * grocery menu
        * inventory menu
* use case 2: cooking
    * main menu
        * recipe menu
        * inventory menu
        * substitution menu
* use case 3: meal planning
    * main menu
        * grocery menu
        * recipe menu
* use case 4: inventory management
    * main menu
        * inventory menu
* use case 5: application management
    * main menu
        * recipe menu
        * inventory menu
        * substitution menu
        * grocery menu

Below is the main-menu activity diagram along with each of the sub-menu activity diagrams.

# Main Menu

<img width="756" height="664" alt="menu_main" src="https://github.com/user-attachments/assets/da92a9d0-9b98-4ef3-9d1a-413622be9111" />

# Recipe Menu

<img width="800" height="665" alt="menu_recipe" src="https://github.com/user-attachments/assets/2c8ed9e8-a89f-4c24-94b4-38f11b2723ff" />

## Recipe Menu - Search For A Recipe

<img width="1030" height="383" alt="recipe_search" src="https://github.com/user-attachments/assets/355b8ec1-290c-4e6b-8a9f-db7ddcf5ca4c" />

## Recipe Menu - Add A Recipe

<img width="1357" height="355" alt="recipe_add" src="https://github.com/user-attachments/assets/85c95a88-f8f9-40f5-b782-a38d453c5524" />

## Recipe Menu - Edit A Recipe

<img width="1052" height="353" alt="recipe_edit" src="https://github.com/user-attachments/assets/d6f685b0-bd9e-4807-9f3a-3190239e7106" />

## Recipe Menu - Delete A Recipe

<img width="1065" height="373" alt="recipe_delete" src="https://github.com/user-attachments/assets/4d5418d7-0f6d-4ea6-902d-41401f3ca323" />

# Grocery List Menu

<img width="782" height="809" alt="menu_grocery" src="https://github.com/user-attachments/assets/fe3f5f68-9847-401e-b0a8-4917a2d55e95" />

## Grocery List Menu - Add Item To Grocery List

<img width="724" height="389" alt="grocery_add" src="https://github.com/user-attachments/assets/2de75999-84eb-4047-b126-c65357cabc08" />

## Grocery List Menu - Mark Item On Grocery List

<img width="963" height="404" alt="grocery_mark" src="https://github.com/user-attachments/assets/5cde61b2-f92c-46cb-9795-9c15bb6ea86b" />

## Grocery List Menu - Display Grocery List

<img width="581" height="194" alt="grocery_list" src="https://github.com/user-attachments/assets/0a247817-0b70-4356-b4d0-554577fd3ef2" />

## Grocery List Menu - Delete Item On Grocery List

<img width="1067" height="404" alt="grocery_delete" src="https://github.com/user-attachments/assets/15fca636-b178-4ebb-9a61-54d9bc5b124c" />

## Grocery List Menu - Clear Grocery List

<img width="543" height="188" alt="grocery_clear" src="https://github.com/user-attachments/assets/88d22196-da71-44f3-bd68-b8624f7031bc" />

# Ingredient Substitution Menu

<img width="776" height="534" alt="menu_substitutions" src="https://github.com/user-attachments/assets/036e84ef-f748-4dfd-acb1-2e5421ca4f0c" />

## Ingredient Substitution - Add Substitution

<img width="1221" height="415" alt="substitution_add" src="https://github.com/user-attachments/assets/db3c5899-0532-4738-9234-4b1b6f843462" />

## Ingredient Substitution - Delete Substitution

<img width="1044" height="406" alt="substitution_delete" src="https://github.com/user-attachments/assets/e837640c-8b92-49dd-b6e7-673e8c1e49ba" />

## Ingredient Substitution - Search Substitution

<img width="1196" height="387" alt="substitution_search" src="https://github.com/user-attachments/assets/c39adfd5-d354-4bf1-9580-6f02d72d59fe" />

# Inventory Management Menu

<img width="759" height="657" alt="menu_ingredient" src="https://github.com/user-attachments/assets/e7ef4a4d-3074-4185-a06d-937df29e8a57" />

## Inventory Management - Add To Ingredient's Stock

<img width="1219" height="438" alt="inventorymanagement_add" src="https://github.com/user-attachments/assets/cc4f21e4-ce7f-4b8e-88be-48d9a08422fc" />

## Inventory Management - Remove From Ingredient's Stock

<img width="1209" height="415" alt="inventorymanagement_remove" src="https://github.com/user-attachments/assets/dfc63d46-f7ba-4e06-bbe5-e9af71c2daa1" />

## Inventory Management - List Ingredients

<img width="715" height="264" alt="inventorymanagement_list" src="https://github.com/user-attachments/assets/c4cb362d-4cbd-4952-8b62-3eff7e7455a7" />

## Inventory Management - Add new Ingredient

<img width="864" height="416" alt="inventorymanagement_add_new" src="https://github.com/user-attachments/assets/ac059896-4caa-41c6-a882-72f459f07712" />

# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 9 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table can have the following structure*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
| <b> Recipeingredient Table </b> | | | | | relationship to tables: <br> Recipe, Ingredient, Unit |
| id | Integer | primary_key | Id of the recipe | Proxies certain recipe with ingredient information | ForeignKey recipe.id |
| ingredient_id | Integer | primary_key | Id of the recipes ingredient | Proxies certain ingredient with this table | ForeignKey ingredient.id |
| amount | Integer | | Amount of the ingredient within certain recipe |  | |
| unit_id | Integer | primary_key | Specifies the unit, E.G "Cups" |  | ForeignKey unit.id |
| | | | | | |
| <b> Recipe table </b> | | | | | relationship to User table |
| id | Integer | primary_key | Id of the recipe |  | |
| user_id | Integer |  | Links user with certain recipe |  | ForeignKey user.id |
| name | String | 64 characters, not nullable, unique | Name of the recipe |  | |
| difficulty | String | 20 characters | Tells how difficult the recipe is to follow | is nullable | |
| description | String | 2000 characters, not nullable | The recipe text | | |
| | | | | | |
| <b> User table </b> | | | | | |
| id | Integer | primary_key | id of the user |  | |
| name | String | 100 characters, not nullable | Name of the user | | |
| address | String | 100 characters | Address of the user | is nullable | |
| email | String | 100 characters, not nullable, unique | Email of the users | | |
| password | String | 100 characters, not nullable | Password of the user | | |
| | | | | | |
| <b> Ingredient table </b> | | | | | |
| id | Integer | primary_key | Id of the ingredient | | |
| name | String | 100 characters | unique, not nullable | | |
| | | | | | |
| <b> Unit table </b> | | | | | |
| id | Integer | primary_key | Id of the unit | | |
| unit | String | not nullable | The used unit of the ingredient, E.G "cups" | | |
| | | | | | |


:pencil2: *Do not forget to include a diagram presenting the relations*
[[https://github.com/istedee/Cookbook/blob/master/images/database_design.png|alt=database_diagram]]

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
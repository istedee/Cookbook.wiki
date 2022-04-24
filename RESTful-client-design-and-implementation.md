# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 35 points)</strong>
</summary>

<bloquote>
You can get a maximum of 25 points after completing this section for your client. In addition you can score 10 additional points for implementing an auxiliary service.
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---


:pencil2: Our client is a simple terminal client that allows the user to create a user and add recipes to user's cookbook. In this application the API provides the pen and paper for your digital cookbook. Users that for example have a shared machine at home can write down their recipes and check them from the client afterwards. That way those recipes wont get lost and you know always who was the brilliant mind behind the recipe. Link relation are used in the client so there are no hard coded URLs written in the client except for the entrypoint and initializing the recipe menu.

The structure of the client menu is divided to two parts. There is the "user" menu and "recipe" menu. The user menu is the first menu where you can create the user and select a user. You can also list created users and delete seleceted user. When you select user in the user menu you get to the recipe menu which is the "cookbook". In that menu you can create recipes, list all recipes where you will see minimal information about the recipes, inspect a certain recipe that offers complete information and you can also delete selected recipes.

In the user menu used resources are User collection and User item. When listing all users or creating new users client is using GET and POST methods of the User collection. When selecting a user for the next menu or deleting a user the User item GET and DELETE methods are used.

In the recipe menu the used resources are Recipe collection and Recipe item for similiar operations like in the user menu.

If the user wants to create a recipe for its cookbook and list all recipes, the case goes like this: user menu - (select) user - recipe menu - add recipe - recipe menu - recipes - recipe menu - exit recipe - user menu - exit

![Blank diagram(1)](https://user-images.githubusercontent.com/55876929/164992391-e8f8682a-dc8e-40f8-b5aa-8275c498c850.png)


---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![Screenshot from 2022-04-24 22-25-05](https://user-images.githubusercontent.com/55876791/164993121-104449dd-34f7-49b0-a4ab-c00d13d2ffb0.png)

![Screenshot from 2022-04-24 22-25-13](https://user-images.githubusercontent.com/55876791/164993131-83d0bee6-8661-42df-ad8a-aa9236c525d9.png)

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2:
![Blank diagram](https://user-images.githubusercontent.com/55876929/164990135-6780afaa-1c4b-4165-b10d-aa16d9abe81f.png)


## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests.</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

* user menu <img width="734" alt="Näyttökuva 2022-4-24 kello 17 16 03" src="https://user-images.githubusercontent.com/55876929/164981136-7ff630fe-e048-4eb6-a0a4-69d0dd13e397.png">

* user creation <img width="197" alt="Näyttökuva 2022-4-24 kello 17 17 17" src="https://user-images.githubusercontent.com/55876929/164981180-8874b9ad-a40b-49c3-a01c-35cd74e3ac16.png">

* list users <img width="198" alt="Näyttökuva 2022-4-24 kello 17 17 24" src="https://user-images.githubusercontent.com/55876929/164981172-191205ea-17cf-42a6-a903-ee9458557b1c.png">

* general user selection <img width="194" alt="Näyttökuva 2022-4-24 kello 17 17 44" src="https://user-images.githubusercontent.com/55876929/164981166-9a01afa0-ab04-4cc2-b3f1-6b5fbb7e4630.png">

* recipe menu <img width="176" alt="Näyttökuva 2022-4-24 kello 17 18 25" src="https://user-images.githubusercontent.com/55876929/164981161-a095bb54-9058-4377-bbcf-ab270ac30ce5.png">

* inspect recipe <img width="375" alt="Näyttökuva 2022-4-24 kello 17 20 24" src="https://user-images.githubusercontent.com/55876929/164981148-798459d1-fd07-4d31-abf4-092d9b0e6e02.png">

* inspect recipe <img width="264" alt="Näyttökuva 2022-4-24 kello 17 18 40" src="https://user-images.githubusercontent.com/55876929/164981156-c1bfe2a7-0d34-4d6a-a9b0-4d88d789b89c.png">

* list all recipes <img width="246" alt="Näyttökuva 2022-4-24 kello 17 32 34" src="https://user-images.githubusercontent.com/55876929/164981757-409036c9-9037-4667-92aa-96e487c8086f.png">

* add recipe <img width="681" alt="Näyttökuva 2022-4-24 kello 17 36 54" src="https://user-images.githubusercontent.com/55876929/164981766-f4fa80ba-1b29-4516-93d4-b24b0b745d39.png">





---


# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: *Write your description here*

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
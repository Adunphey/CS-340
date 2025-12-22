# CS-340
Client/Server Development

# CRUD Python Module - AniamlShelter Project

#Project Purpose
This project uses python and MongoDB to perform Create, Read, Update, and Delete operations
on the Austin Animal Center (AAC) dataset. The CRUD functions are written inside the AniamlShelter class in the file CRUD_Python_Module.py.

# Tools Used
-Python3
-MongoDB
-pymongo library
-Jupyter Notebook
- AAC dataset

# Installation

1. Import the AAC dataset:
	mongoimport --type csv --headerline --file ./datasets/aac_shelter_outcomes.csv -d aac -c animals

2. Start a Mongo shell:
mongosh
use aac

3. Confirm the data:
db.animals.count()
db.animals.findOne()

# Using the CRUD Module

from CRUD_Python_Module import AnimalShelter
shelter = AnimalShelter()

#create
shelter.create({"animal_id": "TEST999", "name": "Test Animal"})

#read
list(shelter.read({"animal_id": "TEST999"}))

#update
shelter.update({"animal_id": "TEST999"}, {"name": "Updated Aniaml"})

#delete
shelter.delete({"animal_id": "TEST999"})

#Testing

ALL CRUD funtions were tested in ProjectOneTestScript.ipynb. The notebook includes create, read, update, delete, and final read tests.

# Reproducibility
To reproduce:
- Run CRUD_Python_Module.py
-open ProjectOneTestScript.ipynb
- Run each cell to verify CRUD operations


# Project Two Integration

This CRUD Python module is used by the CS-340 Project Two Dashboard to support interactive filtering and data retrieval for the Grazioso Salvare client. The module is imported into the dashboard notebook and used to execute MongoDB queries based on user selected rescue criteria.

# import 
from CRUD_Python_Module import animalShelter

# Authentication
- DataBase name AAC
-Collection name, animals
-Authentication- enabled

# Filtering

-Water Rescue
-Mountain/wilderness rescue
-disaster 

#
-Breed
-Sex
-age

# Dashboard Components
-Interactive data table
-breed distribution pie chart
-geolocation map

# Portfolio Journal Reflection

During this course, I worked on developing programs that are easy to comprehend, maintain, and change by keeping functionality modular and isolating concerns. I could see this very clearly in my CRUD Python module from Project One, which I used again in Project Two to link the dashboard widgets to the MongoDB database. I could apply the same logic in other notebooks without having to rewrite queries since I put all the database actions in the AnimalShelter class. This method made it easy to test, fix, and add to the code, and it let me focus on the dashboard's features instead of the minutiae of how the database worked. This CRUD module might be used again in the future for other apps that utilize MongoDB, or it could be changed slightly to work with more datasets or clients.

As a computer analyst, I learned to start by figuring out what the customer needed and then work backwards to develop the application logic and database queries that would meet those needs. I carefully looked into the criteria for the different types of rescues and turned them into particular MongoDB queries that the Grazioso Salvare dashboard could use to trigger events. This method was more organized than in some of the older classes, when assignments were typically more independent or focused only on code. I had to think about how data moved between the database, the Python module, and the user interface for this project. This helped me think more like a systems person. When designing databases to satisfy customer demands in the future, I would keep adopting methods like modular architecture, incremental testing, and explicit query validation.

This research shows why computer scientists' job is so important: they convert raw data into useful tools. My work helps Grazioso Salvare make decisions faster and run more successful rescue operations by building a dashboard that lets them filter, view, and analyze animal shelter data. The company may engage with the data in real time, which saves time and cuts down on mistakes, instead of having to look through information by hand. This kind of project shows how careful planning and administration of software and data can directly help a business run better and reach its goals.

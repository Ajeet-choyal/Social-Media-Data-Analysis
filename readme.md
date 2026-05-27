# Social Media Data Analysis

## Overview
This project is an end-to-end data analysis pipeline built in **pure Python** (without external libraries like Pandas or NumPy). It simulates the backend data operations of a fictional social media platform called "CodeBook". The project covers loading raw JSON data, data cleaning, and building two foundational recommendation engines using Python data structures.

## Features Built

### 1. Data Loading & Exploration
* Parses raw, nested JSON data containing user profiles, friend connections, and page likes.
* Maps complex relationships using Python dictionaries and lists.

### 2. Data Cleaning & Structuring
Real-world data is messy. This module cleans the raw data dump by:
* Removing users with missing or blank names.
* Deduplicating friend entries using `set()` operations.
* Filtering out inactive users (those with zero friends and zero liked pages).
* Deduplicating the master list of pages to ensure data integrity.

### 3. "People You May Know" (Friend Recommendation Engine)
* Analyzes the network graph to find mutual connections between users who are not currently friends.
* Recommends new friends by ranking them based on the highest number of mutual connections.

### 4. "Pages You Might Like" (Collaborative Filtering)
* Implements a basic collaborative filtering algorithm to recommend content.
* Identifies users with similar interests (shared page likes) and recommends other pages those similar users engage with, ranked by connection strength.

## Technologies Used
* **Language:** Python 3
* **Libraries:** `json` (Standard Library)
* **Concepts:** Data Structures (Dictionaries, Lists, Sets), Collaborative Filtering, Data Cleaning

## Setup and Usage

### Prerequisites
* Python 3.x installed on your machine.

### Installation
1. Clone this repository to your local machine:
   ```bash
   git clone [https://github.com/Ajeet-choyal/Social-Media-Data-Analysis.git](https://github.com/Ajeet-choyal/Social-Media-Data-Analysis.git)
# Cleaning-messy-data
{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "897120e2",
   "metadata": {},
   "source": [
    "# Cleaning Messy Data: My First Kaggle Notebook\n",
    "\n",
    "**By Jaziba Luqman**\n",
    "\n",
    "I am learning data analytics with the Google Data Analytics Professional Certificate. I am on Course 4: *Process Data from Dirty to Clean*.\n",
    "\n",
    "This notebook is my practice of that course. I take a small, messy customer list, find what is wrong with it, and clean it step by step.\n",
    "\n",
    "The ideas are the same as in Course 4: check the data first, fix inconsistent text, remove duplicates, handle missing values, and fix dates and numbers so the data can be used.\n",
    "\n",
    "The dataset here is made up, and it is built right inside this notebook, so it runs anywhere with no download needed."
   ]
  },
  {
   "cell_type": "markdown",
   "id": "9eaa29d5",
   "metadata": {},
   "source": [
    "## 1. The messy data\n",
    "\n",
    "First, I make a small customer list on purpose with the usual problems:\n",
    "- the same person entered twice, with different spacing and capitals\n",
    "- missing ages and amounts\n",
    "- the same city written three different ways\n",
    "- extra spaces in names\n",
    "- dates in different formats\n",
    "- amounts stored as text with `$` and commas"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "2592c9c0",
   "metadata": {},
   "outputs": [],
   "source": [
    "import pandas as pd\n",
    "\n",
    "data = {\n",
    "    \"Customer\": [\"  ali khan\", \"Sara Ahmed\", \"Ali Khan\", \"bilal  raza\", \"Ayesha Noor\", \"Sara Ahmed\", \"Omar Farooq\", \"  ayesha noor\", \"Hina Shah\", \"Bilal Raza\"],\n",
    "    \"Age\": [28, None, 28, 35, 24, 31, None, 24, 29, 35],\n",
    "    \"City\": [\"karachi\", \"Lahore\", \"Karachi \", \"KARACHI\", \"Islamabad\", \"lahore\", \"Karachi\", \"Islamabad\", \"Lahore\", \"Karachi\"],\n",
    "    \"Order_Date\": [\"2026-01-05\", \"2026-05-01\", \"2026-01-05\", \"Jan 7, 2026\", \"2026-01-08\", \"2026-01-06\", \"2026-07-01\", \"2026-01-08\", \"2026-01-09\", \"Jan 7, 2026\"],\n",
    "    \"Amount\": [\"$1,200\", \"850\", \"$1,200\", \"$950\", \"1,100\", \"$850\", \"700\", \"$1,100\", None, \"$980\"],\n",
    "}\n",
    "\n",
    "df = pd.DataFrame(data)\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "43c50e86",
   "metadata": {},
   "source": [
    "## 2. Check what is wrong\n",
    "\n",
    "Before fixing anything, I check the shape and the missing values. This is the habit from Course 4: look first, clean second."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "f81b1858",
   "metadata": {},
   "outputs": [],
   "source": [
    "print(\"Rows and columns:\", df.shape)\n",
    "print()\n",
    "print(\"Missing values in each column:\")\n",
    "print(df.isna().sum())"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "89135fb2",
   "metadata": {},
   "source": [
    "## 3. Fix the text: names and cities\n",
    "\n",
    "Names have extra spaces and mixed capitals. Cities are the same place written as `karachi`, `Karachi ` and `KARACHI`. If I left them like this, a count by city would treat them as three different cities, and the same person would look like two different people.\n",
    "\n",
    "I strip the extra spaces and use title case, so every name and city looks the same way."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "d9230f65",
   "metadata": {},
   "outputs": [],
   "source": [
    "df[\"Customer\"] = df[\"Customer\"].str.strip().str.replace(r\"\\s+\", \" \", regex=True).str.title()\n",
    "df[\"City\"] = df[\"City\"].str.strip().str.title()\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "68723319",
   "metadata": {},
   "source": [
    "## 4. Remove duplicates\n",
    "\n",
    "Now that the text is consistent, I can see the duplicate: Ali Khan appears twice with the same age, city, date and amount. In real data, duplicates can come from the same order being entered twice. I keep the first copy and drop the rest."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "178a958d",
   "metadata": {},
   "outputs": [],
   "source": [
    "print(\"Duplicate rows:\", df.duplicated().sum())\n",
    "df = df.drop_duplicates()\n",
    "print(\"Rows after removing duplicates:\", len(df))\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "5fd4f462",
   "metadata": {},
   "source": [
    "## 5. Handle missing ages\n",
    "\n",
    "Two ages are missing. I fill them with the median age of the customers I do have. The median is a safe choice here because it is not pulled up or down by one very high or very low age.\n",
    "\n",
    "I note this choice in the notebook, so anyone reading it knows the ages were filled in, not originally there."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "b1c6e38e",
   "metadata": {},
   "outputs": [],
   "source": [
    "median_age = df[\"Age\"].median()\n",
    "df[\"Age\"] = df[\"Age\"].fillna(median_age)\n",
    "print(\"Median age used to fill the gaps:\", median_age)\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "13e78736",
   "metadata": {},
   "source": [
    "## 6. Clean the Amount column\n",
    "\n",
    "Amounts are stored as text, some with `$` and commas, and one is missing. I remove the `$` and commas, turn the column into numbers, and fill the missing amount with the median amount."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "8fec8b07",
   "metadata": {},
   "outputs": [],
   "source": [
    "df[\"Amount\"] = df[\"Amount\"].str.replace(\"$\", \"\", regex=False).str.replace(\",\", \"\", regex=False)\n",
    "df[\"Amount\"] = pd.to_numeric(df[\"Amount\"])\n",
    "median_amount = df[\"Amount\"].median()\n",
    "df[\"Amount\"] = df[\"Amount\"].fillna(median_amount)\n",
    "print(\"Median amount used to fill the gaps:\", median_amount)\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "a7b7101a",
   "metadata": {},
   "source": [
    "## 7. Fix the dates\n",
    "\n",
    "Order dates are in different formats, for example `2026-01-05` and `Jan 7, 2026`. I convert them all to one date format, so I can sort by date and compare orders over time."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "0c3603c9",
   "metadata": {},
   "outputs": [],
   "source": [
    "df[\"Order_Date\"] = pd.to_datetime(df[\"Order_Date\"], format=\"mixed\")\n",
    "df = df.sort_values(\"Order_Date\")\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "254de7f0",
   "metadata": {},
   "source": [
    "## 8. The clean result\n",
    "\n",
    "No missing values, no duplicates, cities and names in one consistent format, amounts as numbers, and dates in one format.\n",
    "\n",
    "A quick check by city shows why the cleaning mattered: Karachi is now counted as one city, not three."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "fd851ed7",
   "metadata": {},
   "outputs": [],
   "source": [
    "print(\"Missing values after cleaning:\")\n",
    "print(df.isna().sum())\n",
    "print()\n",
    "print(\"Orders by city:\")\n",
    "print(df[\"City\"].value_counts())\n",
    "print()\n",
    "print(\"Total amount:\", df[\"Amount\"].sum())\n",
    "df"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "2fda65db",
   "metadata": {},
   "source": [
    "## What I learned\n",
    "\n",
    "- Always check the data before cleaning it: shape and missing values first.\n",
    "- Inconsistent text hides problems: `karachi`, `Karachi ` and `KARACHI` are the same city, but a computer counts them as different, and the same person can look like two people.\n",
    "- Clean the text before looking for duplicates, or the duplicates stay hidden.\n",
    "- Every fix should be noted: I filled missing ages and amounts with the median, and I kept the first copy of a duplicate row.\n",
    "- Clean data is usable data: after these steps, I can count orders by city, add up amounts, and sort by date without errors.\n",
    "\n",
    "Next, I want to try the same steps on a real Kaggle dataset, using SQL and spreadsheets as well as Python."
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "name": "python",
   "version": "3.11"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}

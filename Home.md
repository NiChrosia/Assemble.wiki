### Notice
this is all a theoretical description of a simplified system, sorry for the lack of documentation

## Overview

The assembly system can be described using three core concepts: the recipe, the adapter, and the inventory. The recipe interacts with the inventory through the adapter, allowing it to use any kind of inventory.

## Recipes

A recipe has two main features: the elements of the recipe itself, and the functions performed with it.
The elements are simply the ingredients and the result.
The functions, instead, are generally two things: an inventory matcher, and a crafting function.

The inventory matcher tests whether an inventory has the necessary ingredients for crafting.
The crafting function, as the name implies, crafts the item, consuming the ingredients and producing the result.

A slightly more advanced model is the incremental recipe, where continuous inputs and outputs are processed, but that
can be discussed later.

## Inventory

The inventory is simply any object that contains the storage for the elements of the recipe. This could be a chest,
a furnace, or even a hopper.

## Adapter

This is an abstract layer on top of the inventory that allows us to interact with any kind of inventory, from the recipe.
It generally consists of getter and setter methods for the elements of the recipe.
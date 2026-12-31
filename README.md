# Food Recipe App

Java Android source for browsing Spoonacular recipes, searching by tag and opening ingredients, instructions and similar recipes.

## Code tour

- MainActivity.java handles search and category selection.
- RequestManager.java calls Spoonacular through Retrofit and rejects unsuccessful or empty responses.
- RecipeDetailsActivity.java coordinates the detail view. The adapters bind results to lists.

## Integration

These are source files, not a complete Android Studio build. Restore the matching Gradle project, layouts, manifest and resources before running. Use package com.example.reciepeapp. Provide the api_key resource locally and keep credentials outside Git. Use a backend for production secrets.

## Manual checks

1. Submit whitespace. No request or spinner should start.
2. Search for pasta, then open a result and check the ingredients.
3. Disable network access and search again. The loading dialog should close with a retry message.
4. Restore connectivity and try a category filter.

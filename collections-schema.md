## User

``` js
({
    username: {
      type: String,
      required: true
    },
    firstName: {
      type: String,
      required: true
    },
    lastName: {
      type: String,
      required: true
    },
    email: {
      type: String,
      required: true
    },
    hashedPassword: {
      type: String,
      required: true
    },
    profileImageUrl: {
      type: String
    },
    completedRecipe: [
      {
        recipeId: {
          type: Schema.Types.ObjectId,
          ref: 'Recipe'
        }
      }
    ]
}, {
    timestamps: true
})
```

***

## Recipe

``` js
({
  country: {
    type: String,
    required: true
  },
  recipeName: {
    type: String,
    required: true
  },
  recipeAuthor: {
    type: String,
    required: true
  },
  ingredients: [
    {
      name: {
        type: String,
        required: true
      },
      amount: {
        type: Number,
        required: false
      },
      unit: {
        type: String,
        required: false
      }
    }
  ],
  nutrition: {
    nutrients: [
      {
        name: {
          type: String,
          required: true
        },
        amount: {
          type: Number,
          required: true
        },
        unit: {
          type: String,
          required: true
        },
        percentOfDailyNeeds: {
          type: Number,
          required: true
        }
      }
    ]
  },
  prepTime: {
    type: Number
  },
  servings: {
    type: Number
  },
  recipeInstructions: [
    {
      number: {
        type: Number,
        required: true
      },
      step: {
        type: String,
        required: true
      }
    }
  ],
  tags: {
    type: [String]
  },
  photoUrl: {
    type: String,
    required: true
  }
})
```

***

## Review

``` js
(
  {
    user: {
      type: Schema.Types.ObjectId,
      ref: "User",
    },
    recipe: {
      type: Schema.Types.ObjectId,
      ref: "Recipe",
    },
    title: {
      type: String,
      required: true,
    },
    text: {
      type: String,
      required: true,
    },
    wouldMakeAgain: {
      type: Boolean,
      required: true,
    },
    wouldRecommend: {
      type: Boolean,
      required: true,
    },
    starRating: {
      type: Number,
      required: true,
    },
    imageUrls: {
      type: [String],
      required: false
    }
  },
  {
    timestamps: true,
  }
)
```

***

## Favorite

``` js
(
  {
    user: {
      type: Schema.Types.ObjectId,
      ref: "User",
    },
    recipe: {
      type: Schema.Types.ObjectId,
      ref: "Recipe",
    },
  },
  {
    timestamps: true,
  }
)
```
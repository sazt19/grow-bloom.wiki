# Laravel Plant Manager — Code Style Guide

## Overview

**Project:** Grow & Bloom   
**Stack:** Laravel · PHP · Blade  
**Purpose:** Define coding style, naming conventions, formatting rules, and readability standards.
**Language:** English

This guide defines **how code must be written**, not architectural decisions.

## 1. Naming Conventions

## Rules

| Element | Convention | Example |
|--------|-----------|--------|
| Classes | PascalCase | `PlantController`, `Plant` |
| Methods | camelCase | `getName`, `setPrice` |
| Variables | snake_case | `$view_data`, `$plant_list` |
| Database | snake_case | `created_at`, `image_url` |
| Views | snake_case | `plant_list.blade.php` |
| Routes | dot notation | `plant.index` |

#### Correct

```php
class PlantController extends Controller
{
    public function getFeaturedPlants(int $limit): Collection
    {
        $featured_plants = Plant::all();

        return $featured_plants;
    }
}
```
#### Incorrect
```
class plantcontroller extends Controller
{
    public function get_featured_plants($limit)
    {
        $FeaturedPlants = Plant::all();

        return $FeaturedPlants;
    }
}
```

## 2. Type
- All functions must have parameter and return types.

#### Correct
```
public function show(int $id): View
{
    return view('plants.show');
}
```
#### Incorrect
```
public function show($id)
{
    return view('plants.show');
}
```

## 3. Brace placement
- Classes -> next line
- Methods -> next line
- Conditionals -> same line

#### Correct
```
class PlantController extends Controller
{
    public function store(Request $request): RedirectResponse
    {
        if ($request->has('name')) {
            return redirect()->route('plant.index');
        }

        return redirect()->route('plant.create');
    }
}
```
#### Incorrect
```
class PlantController extends Controller {
    public function store(Request $request): RedirectResponse {
        if ($request->has('name'))
            return redirect()->route('plant.index');
    }
}
```

## 4. Code Spacing
- Separate logical blocks
- One blank line before return 
- Avoid excessive empty lines

#### Correct
```
public function index(): View
{
    $view_data = [];
    $view_data['plants'] = Plant::all();

    return view('plants.index')->with('viewData', $view_data);
}
```
#### Incorrect
```
public function index(): View
{


    $view_data = [];

    return view('plants.index')->with('viewData', $view_data);
}
```

## 5. Single quotes preferred 
#### Correct
```
$title = 'Plant List';
$route = 'plant.index';
```
#### Incorrect
```
$title = "Plant List";
```

## 6. Imports
- Use 'use' at the top of the code

#### Correct
```
use App\Models\Plant;
use Illuminate\Http\Request;
```
#### Incorrect
```
$plant = \App\Models\Plant::find(1);
```

## 7. Blade formatting 
- No raw PHP (use layouts)
- Let the code breathe

#### Correct
```
@extends('layouts.app')

@section('content')
  <h1>{{ $viewData['title'] }}</h1>

  @foreach ($viewData['plants'] as $plant)
    <p>{{ $plant->getName() }}</p>
  @endforeach
@endsection
```
#### Incorrect
```
@extends('layouts.app')

@section('content')
    <h1>{{ $viewData['title'] }}</h1>
@endsection
```


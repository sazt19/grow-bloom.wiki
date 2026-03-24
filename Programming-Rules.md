## Overview
This wiki defines the programming standards and architecture rules for the project.

## Sections

- [Architecture](Architecture)
- [Controllers](Controllers)
- [Models](Models)
- [Views](Views)
- [Database](Database)
- [Validation & Security](Security)
- [Project Standards](Standards)

# Architecture

## Overview

This project follows a simplified MVC structure:

- Controllers → Handle request flow
- Models → Encapsulate and validate
- Views → Render UI

## Rules

### R01 — Single Responsibility (Controllers)

Controllers must:
- Receive input
- Validate input
- Return response

They must NOT:
- contain business logic

### R02: $viewData Pattern

All data must be sent using `$viewData`.

#### Correct

```php
$viewData = [];
$viewData['plants'] = Plant::all();

return view('plants.index')->with('viewData', $viewData);
```

#### Incorrect

```return view('plants.index', [
    'title' => 'Plant List',
    'plants' => Plant::all(),
]);
```
### R03: Named routes with consistent pattern

All routes must:
- Be explicitly named
- Use singular names
- Use English throughout

#### Correct
```
Route::get('/plants', 'App\Http\Controllers\PlantController@index')
    ->name('plant.index');
```

#### Incorrect
```Route::get('/plants', [PlantController::class, 'index']);
Route::get('/productos', ...)->name('plants.index');
Route::get('/plants/{id}', ...)->name('ver.planta');
```

### R04: Explicit HTTP and no logic in routes
- Routes should only invoke controller methods
- Do not repeat HTTP in the URL when the route method already expresses it. 

#### Correct
```
Route::get('/plants', 'App\Http\Controllers\PlantController@index')
    ->name('plant.index');
```
#### Incorrect
```
Route::get('/plants', function () {
    $plants = Plant::all();
    return view('plants.index', ['plants' => $plants]);
});
```

### R06: All controller methods must be typed
Every controller method must have:
- Parameter types
- Return types

#### Correct
```
public function show(int $id): View
```
#### Incorrect
```
public function index()
```

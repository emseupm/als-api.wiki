
## API Endpoints

### Assembly Lines

- **URL:** /v1/assembly_lines
- **AngularJS Usage Example:** AssemblyLine.query()

```
[
  {
    "id": 1,
    "name": "Ford Focus",
    "stations": [
      { "id": 1, "name": "Engine Assembly", "estimated_time": 400},
      ...
    ]
  },
  {
    "id": 2,
    "name": "LG Washing Machine",
    "stations": [
      { "id": 1, "name": "Case Assembly", "estimated_time": 900},
      ...
    ]
  },
  ...
]
```

- **URL:** /v1/assembly_lines/2
- **AngularJS Usage Example:** AssemblyLine.get({ id: 2 })

```
{
  "id": 2,
  "name": "LG Washing Machine",
  "stations": [
    { "id": 1, "name": "Case Assembly", "estimated_time": 900},
    ...
  ]
}
```
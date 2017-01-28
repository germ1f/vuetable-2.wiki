Update projet of @ratiw: I had possibility to add filters under column.

You have just to add in table columns :

`searchField: true,`

Like this :
```
{
      name: 'email',
      sortField: 'email',
      visible: true
      visible: true,
      searchField: true,
},
```

And in api route you can put this code :

```
    if ($request->exists('filter') && $request->exists('filterOn') ) {
        if(Schema::hasColumn('users', $request['filterOn'])) {
            $query->where(function ($q) use ($request) {
                $value = "%{$request->filter}%";
                $q->where($request['filterOn'], 'like', $value);
            });
        }
    }
```
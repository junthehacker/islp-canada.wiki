Website contents are stored in key/value pairs. All value have two sections: `English` and `French`, which well, corresponding to each language.

## Create a New Key/Value Pair

*This section is mainly for developers, and users who are comfortable with modifying source code.*

1. Go to [Content] section within admin portal.

![](https://www.evernote.com/l/Aq2suHSYMFFMa5iMSUkn3ff307P8l8NZST8B/image.png)

2. Click on [Create New Text Resource] button.

![](https://www.evernote.com/l/Aq2Jz-itzJBFu69HpWzLXg3n0gCHvh8DGy8B/image.png)

3. Fill all required fields, and click [Create]

![](https://www.evernote.com/l/Aq1Y7PvbpG1MiYxJ0XDpEjqQ-cB0hFLH2FkB/image.png)

If you are not sure about French content yet, simply use the same content as English one, you can always edit it later.

## Edit Key/Value Pair
1. Go to [Content] section within admin portal.

![](https://www.evernote.com/l/Aq2suHSYMFFMa5iMSUkn3ff307P8l8NZST8B/image.png)

2. Find the key/value pair you wish to edit, and click [Actions] -> [Edit].

![](https://www.evernote.com/l/Aq3WjGayKyZGrKF5phXSVk6wG46s65GgvZoB/image.png)

3. Edit the fields you wish to update, then click [Save].

![](https://www.evernote.com/l/Aq2WUnXOWBhHsLOlV3Yoj4VJvqSvOQMMKh8B/image.png)

## Insert Key/Value Pair Into Page

*This section is mainly for developers, and users who are comfortable with modifying source code.*

Key/Value pairs can be inserted into any pages. By default it will display English content, however if the link contains `?lang=fr`, then French content will be displayed.

To insert content into page, first open the blade template, and add the following lines on top of the file.

```php
@php
    use App\StringResource;
@endphp
```

Then, you can simply insert the content using curly brackets.

If you want to escape HTML.
```php
{{ StringResource::get('identifier') }}
```

If you want to keep HTML.
```php
{!! StringResource::get('identifier') !!}
```
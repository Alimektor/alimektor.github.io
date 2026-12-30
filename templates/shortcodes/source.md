````{{ syntax | default(value="bash") }}
{{ load_data(path=path, format="plain") | trim_end | safe }}
````

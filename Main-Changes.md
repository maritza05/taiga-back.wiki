The taiga-back version is almost the same that in the official repository: https://github.com/taigaio/taiga-back

This version add the following minor changes: 
* The field real_total_points is added in the file: taiga/projects/userstories/models.py

`real_total_points = models.FloatField(default=0.0, null=False, blank=True,
                                          verbose_name=_("real_total_points"))`

This field track the real points that it take to complete a userstory.

* The field real_total_points is added in the file: taiga/projects/history/freeze_impl.py under the function userstory_freezer(us).

`"real_total_points": us.real_total_points`

This allows to use the item in the defined API.

* The field real_total_points is added in the file: taiga/projects/userstories/serializers.py under the function UserStoryListSerializer.

`real_total_points = Field()`

* Now to save the field in the database you can use the django command: `python manage.py makemigrations`

git pull
cd rivnefish (заходимо в папку з проектом.)
python manage.py shell
Далі тупо копіюємо і вставляємо:

from django.contrib.auth.models import User
from rest_framework.authtoken.models import Token

for user in User.objects.all():
    Token.objects.get_or_create(user=user)

Далі заходимо в адмінку і бачимо, що для всіх користувачів згенеровані токени:
http://api.rivnefish.com/admin/authtoken/token/
# Чек-лист: Обновление Harbor

**Версия:** __________ → __________  
**Дата:**   __________  
**Инженер:** __________  

---

## Подготовка

- [ ] Проверить release notes новой версии Harbor на изменения схемы БД и поддерживаемые пути обновления
- [ ] Скачать **офлайн-установщик** новой версии Harbor и перенести его в закрытый контур через шлюз (проверить SHA-256)
- [ ] Убедиться что образы установщика прошли Trivy-сканирование
- [ ] Проверить обновление на тестовой среде

## Перед обновлением

- [ ] Создать резервную копию БД: `docker exec harbor-db pg_dump -U postgres registry > harbor-db-$(date +%Y%m%d).sql`
- [ ] Создать резервную копию blob: `tar czf harbor-data-$(date +%Y%m%d).tar.gz /data/harbor/registry`
- [ ] Сохранить конфигурацию: `cp harbor.yml harbor.yml.$(date +%Y%m%d)` и каталог сертификатов
- [ ] Записать текущую версию: `docker exec harbor-core cat /harbor/VERSION`
- [ ] Свободно >20 ГБ на диске хранилища

## Обновление

- [ ] Остановить Harbor: `cd /opt/harbor && docker compose down`
- [ ] Отложить старую установку: `mv /opt/harbor /opt/harbor-<старая-версия>` и распаковать новый установщик в `/opt/harbor`
- [ ] Загрузить новые образы: `docker load -i harbor.<версия>.tar.gz`
- [ ] Перенести конфигурацию: `docker run -it --rm -v /:/hostfs goharbor/prepare:<новая-версия> migrate -i /opt/harbor/harbor.yml` (на скопированном `harbor.yml`)
- [ ] Установить: `./install.sh` (с теми же параметрами, что при первичной установке, например `--with-trivy`)
- [ ] Дождаться автоматической миграции БД (журнал: `docker logs -f harbor-core`)

## Проверка

- [ ] `curl -sf https://harbor.internal.company.local/api/v2.0/health` — все компоненты healthy
- [ ] `docker pull harbor.internal.company.local/library/alpine:3.19` — успешно
- [ ] Войти в Harbor UI, проверить список образов
- [ ] Убедиться что сканирование работает
- [ ] Убедиться что правила репликации и robot-аккаунты работают

## Завершение

- [ ] Обновить версию Harbor в техническом паспорте
- [ ] Сделать коммит с новым `harbor.yml` в репозиторий конфигурации

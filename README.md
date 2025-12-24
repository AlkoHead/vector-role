# Ansible Role: Vector

![Ansible Requirements](https://img.shields.io/badge/ansible-%3E%3D%202.10-blue.svg)
[![License](https://img.shields.io/badge/license-MIT-brightgreen.svg)](LICENSE)

Эта роль устанавливает и настраивает **Vector** — высокопроизводительный агент сбора, обработки и отправки логов, метрик и трейсов.

Официальный сайт: https://vector.dev

---

## Требования

- Ansible >= 2.10
- Целевая ОС: Ubuntu 20.04 / 22.04, Debian 11+
- Доступ в интернет для загрузки `.deb`-пакета с `https://packages.timber.io/vector/`

---

## Роли и зависимости

Эта роль **не имеет жёстких зависимостей**, но предполагает, что **ClickHouse или другой приёмник логов уже доступен** (если используется соответствующий sink).

---

## Переменные

Доступные переменные и их значения по умолчанию см. в файле [`defaults/main.yml`](defaults/main.yml):

| Переменная | Значение по умолчанию | Описание |
|-----------|------------------------|--------|
| `vector_version` | `"0.35.0"` | Версия Vector для установки |
| `vector_config_path` | `/etc/vector/vector.yaml` | Путь к конфигурационному файлу |
| `clickhouse_host` | `"127.0.0.1"` | Хост ClickHouse (если используется) |
| `clickhouse_port` | `8123` | Порт ClickHouse HTTP |

> 💡 Конфигурация генерируется из шаблона [`templates/vector.yaml.j2`](templates/vector.yaml.j2). Вы можете адаптировать его под свои нужды.

---

## Пример использования

### В `requirements.yml`:
```yaml
- name: vector
  src: https://github.com/AlkoHead/vector-role.git
  version: main
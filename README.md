# Odoo 20 Technical Course: Equipment Rental

Source code for the Udemy course **Odoo 20 Technical Course** by Saif Islam.
Throughout the course we build one custom Odoo 20 module, `equipment_rental`, from an empty folder to a finished app with models, views, security, reports, wizards, controllers, a customer portal and an OWL dashboard.

## Quick start

Requirements: [Docker Desktop](https://www.docker.com/products/docker-desktop/) and Git.

```bash
git clone https://github.com/saifDiu/odoo20-technical-course.git
cd odoo20-technical-course
docker compose up -d
```

- Odoo 20: http://localhost:8030 (create the database `odoo20_tech`, login `admin` / `admin`)
- VS Code in the browser (optional): http://localhost:8440 (password `course`)
- Your custom modules live in `custom_addons/`.

## One branch per lesson

Every lesson has a branch with the code exactly as it is at the end of that lesson.
Stuck? Compare your code with the lesson branch:

```bash
git fetch
git checkout lesson-02-models          # or: git diff lesson-02-models -- custom_addons
```

| Branch | Lesson |
|---|---|
| `lesson-01-setup` | Environment setup: Docker, Odoo 20, PostgreSQL, VS Code |

`main` always holds the latest finished code.

## License

LGPL-3.0, like Odoo Community.

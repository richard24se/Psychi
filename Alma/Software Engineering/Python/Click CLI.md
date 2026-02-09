# Click CLI 🖱️

> Crear CLIs elegantes en Python.

---

## Instalación

```bash
pip install click
```

---

## Básico

```python
import click


@click.command()
@click.option('--name', '-n', required=True, help='Your name')
@click.option('--count', '-c', default=1, help='Number of greetings')
def hello(name: str, count: int):
    """Simple program that greets NAME COUNT times."""
    for _ in range(count):
        click.echo(f'Hello, {name}!')


if __name__ == '__main__':
    hello()
```

```bash
python cli.py --name John -c 3
```

---

## Groups

```python
@click.group()
def cli():
    """My CLI application."""
    pass


@cli.command()
@click.argument('name')
def create(name: str):
    """Create a new item."""
    click.echo(f'Created: {name}')


@cli.command()
@click.argument('id')
def delete(id: str):
    """Delete an item."""
    if click.confirm(f'Delete {id}?'):
        click.echo(f'Deleted: {id}')


if __name__ == '__main__':
    cli()
```

---

## Progress Bar

```python
import time


@click.command()
def process():
    items = range(100)
    
    with click.progressbar(items, label='Processing') as bar:
        for item in bar:
            time.sleep(0.05)


# Styled output
click.secho('Success!', fg='green', bold=True)
click.secho('Warning!', fg='yellow')
click.secho('Error!', fg='red')
```

---

## Conceptos Relacionados

- [[Typer]] - Click + Type hints
- [[argparse]] - Stdlib
- [[Python Packaging]] - Distribution
- [[Software Engineering]] - Índice

---

*"Create beautiful CLIs."*

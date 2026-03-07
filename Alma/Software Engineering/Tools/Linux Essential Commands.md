# Linux Essential Commands 🐧

> Comandos esenciales de Linux para desarrolladores.

---

## Archivos

```bash
ls -la                    # List all with permissions
find . -name "*.py" -type f  # Find files
grep -rn "pattern" src/   # Search in files
du -sh *                  # Disk usage
df -h                     # Disk free
wc -l file.txt            # Count lines
head -20 file.log         # First 20 lines
tail -f app.log           # Follow log
```

---

## Procesos

```bash
ps aux | grep python      # Find processes
top / htop                # Process monitor
kill -9 <PID>             # Force kill
lsof -i :8000            # What's using port 8000
netstat -tlnp             # Open ports
nohup python app.py &     # Run in background
```

---

## Permisos

```bash
chmod 755 script.sh       # rwxr-xr-x
chmod +x script.sh        # Add execute
chown user:group file     # Change owner
```

---

## Conceptos Relacionados

- [[Docker Multi-Stage Builds]] - Docker
- [[Nginx Configuration]] - Nginx
- [[Terraform Modules]] - IaC

---

*"The terminal is your superpower."*

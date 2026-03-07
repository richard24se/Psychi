# Go CLI Applications 🖥️

> Crear aplicaciones de línea de comandos con Go y Cobra.

---

## Flag Package (stdlib)

```go
package main

import (
    "flag"
    "fmt"
)

func main() {
    name := flag.String("name", "world", "nombre a saludar")
    port := flag.Int("port", 8080, "puerto del servidor")
    verbose := flag.Bool("v", false, "modo verbose")

    flag.Parse()

    fmt.Printf("Hola, %s! Puerto: %d, Verbose: %t\n", *name, *port, *verbose)
    
    // Args sobrantes
    args := flag.Args()
    fmt.Println("Extra args:", args)
}
```

```bash
go run main.go -name=Richard -port=3000 -v extra1 extra2
```

---

## Cobra Framework

```go
import "github.com/spf13/cobra"

var rootCmd = &cobra.Command{
    Use:   "myapp",
    Short: "Mi aplicación CLI",
    Long:  "Descripción larga de mi aplicación CLI en Go",
}

var serveCmd = &cobra.Command{
    Use:   "serve",
    Short: "Iniciar servidor",
    RunE: func(cmd *cobra.Command, args []string) error {
        port, _ := cmd.Flags().GetInt("port")
        fmt.Printf("Servidor en :%d\n", port)
        return startServer(port)
    },
}

var migrateCmd = &cobra.Command{
    Use:   "migrate",
    Short: "Ejecutar migraciones DB",
    RunE: func(cmd *cobra.Command, args []string) error {
        return runMigrations()
    },
}

func init() {
    serveCmd.Flags().IntP("port", "p", 8080, "Puerto del servidor")
    rootCmd.AddCommand(serveCmd)
    rootCmd.AddCommand(migrateCmd)
}

func main() {
    if err := rootCmd.Execute(); err != nil {
        os.Exit(1)
    }
}
```

```bash
myapp serve --port 3000
myapp migrate
myapp --help
```

---

## Progress Bars y Spinners

```go
import "github.com/schollz/progressbar/v3"

func downloadFile() {
    bar := progressbar.Default(100)
    for i := 0; i < 100; i++ {
        bar.Add(1)
        time.Sleep(50 * time.Millisecond)
    }
}
```

---

## Compilar para Múltiples Plataformas

```bash
# Linux
GOOS=linux GOARCH=amd64 go build -o myapp-linux

# macOS
GOOS=darwin GOARCH=arm64 go build -o myapp-mac

# Windows
GOOS=windows GOARCH=amd64 go build -o myapp.exe
```

---

## Conceptos Relacionados

- [[Go Fundamentals]] - Fundamentos
- [[Go Modules and Packages]] - Módulos
- [[Go Error Handling]] - Errores en CLI

---

*"Go compiles to a single binary. No dependencies. No runtime."*

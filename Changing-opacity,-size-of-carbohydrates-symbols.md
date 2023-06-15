Below is a code snippet for changing opacity, size of carbohydrates symbols in 3d glycan structures programmatically in Mol* viewer.

```
      plugin.dataTransaction(async () => {
        for (const struct of plugin.managers.structure.hierarchy.current.structures) {
          for (const comp of struct.components) {
            for (const rep of comp.representations) {
              if (rep.cell?.obj?.label === "Carbohydrate" && rep.cell?.params?.values?.type?.name === "carbohydrate") {
                let values = JSON.stringify(rep.cell.params.values);
                let params =  JSON.parse(values);
                params.sizeTheme.params.value = 0.5;
                params.type.params.alpha = 1;
                await plugin.managers.structure.component.updateRepresentations([comp], rep, params);
              }
            }
          }
        }
      });
```

Glycan image with default opacity and size

![Default_G17689DH_](https://github.com/glygener/glygen-frontend/assets/13891482/e5a7f5a6-b5f6-4fdd-9db4-82d29bd7078c)

Glycan image with opacity = 1 and size = 0.5

![G17689DH_0 4](https://github.com/glygener/glygen-frontend/assets/13891482/ea0fab04-1c72-4dd1-b371-b2badfef2f43)



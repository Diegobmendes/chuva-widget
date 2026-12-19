# chuva-widget

Feed de chuva pra um widget de celular. O arquivo `chuva.json` é regerado de 5 em 5 minutos a partir de um radar
meteorológico público e sempre substitui a versão anterior (o repositório não guarda histórico).

Campos de `chuva.json`:
- `v`: versão do formato (1)
- `at`: quando o arquivo foi gerado (unix). Se estiver velho, o radar falhou e o arquivo é o último bom.
- `radar_at`: horário da imagem de radar usada (unix)
- `nivel`: 0 sem chuva, 1 chuva, 2 chuva forte, 3 temporal
- `estado`: `seco`, `chegando`, `chovendo` ou `parou`
- `chega_min`: minutos até a chuva chegar (só em `chegando`)
- `para_min`: minutos até parar (só em `chovendo`, quando dá pra estimar)
- `passado`: nível nos últimos frames de 10 min, do mais antigo pro mais novo
- `proximo`: nível estimado daqui a 10, 20, 30, 40, 50 e 55 min
- `confianca`: 0 a 1, quanto o movimento da chuva no radar é confiável

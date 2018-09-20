1. In the igo2-lib/ (from /infra-geo-ouverte/igo2-lib) folder (npm install already done), do a : npm run build.libs
2. In the igo2-lib/ folder, do a : npm pack
3. Take the zip created form the pack and extract into the igo2/ (from /infra-geo-ouverte/igo2) folder (npm install already done) node_modules/@igo2/igo2 (replace files)
4. In the igo2/ (from /infra-geo-ouverte/igo2-lib) folder (npm install already done), do : npm run build.prod
5. In the dist/prod a new compiled version of igo2 will be produced.
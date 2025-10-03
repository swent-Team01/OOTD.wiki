# List of the configuration in the Sonar console

## Default parameters for the PR to pass the sonar tests
<img width="878" height="467" alt="Screenshot 2025-10-03 at 11 11 34" src="https://github.com/user-attachments/assets/76f77f9e-fdce-43d3-8da5-904310e5471f" />

## Source File Exclusions (`sonar.exclusions`)
`**/build/**,**/R.java,**/BuildConfig.java,**/*$ViewInjector*.*,**/*$ViewBinder*.*,**/Lambda$*.java,**/*Lambda*.java,**/*$InjectAdapter.java,**/*$ModuleAdapter.java,**/*$ViewInjector*.java,**/generated/**,**/google-services.json,**/firebase.json,**/firestore.rules`

## Source File Inclusions (`sonar.inclusions`)
All the files are included as default expect those excluded

## Test File Exclusions (`sonar.test.exclusions`)
`**/build/**,**/generated/**`

## Test File Inclusions (`sonar.test.inclusions`)
`**/*Test.*,**/*Tests.*,**/androidTest/**,**/test/**,**/*Spec.*`

## Coverage Exclusions (`sonar.coverage.exclusions`)
`**/build/**,**/R.java,**/BuildConfig.java,**/*$ViewInjector*.*,**/*$ViewBinder*.*,**/Lambda$*.java,**/*Lambda*.java,**/*$InjectAdapter.java,**/*$ModuleAdapter.java,**/*$ViewInjector*.java,**/generated/**,**/google-services.json,**/firebase.json,**/firestore.rules,**/*Application.*,**/*Activity.*,**/*Fragment.*,**/di/**,**/dagger/**,**/*Module.*,**/*Component.*,**/*Provider.*`

## Duplication Exclusions (`sonar.cpd.exclusions`)
`**/build/**,**/R.java,**/BuildConfig.java,**/*$ViewInjector*.*,**/*$ViewBinder*.*,**/Lambda$*.java,**/*Lambda*.java,**/*$InjectAdapter.java,**/*$ModuleAdapter.java,**/*$ViewInjector*.java,**/generated/**,**/google-services.json,**/firebase.json,**/firestore.rules,**/test/**,**/androidTest/**,**/*Test.*,**/*Tests.*,**/*Spec.*`

## JaCoCo XML Report Paths (`sonar.coverage.jacoco.xmlReportPaths`)
`**/build/reports/jacoco/jacocoTestReport/jacocoTestReport.xml,**/build/reports/jacoco/*/jacocoTestReport.xml,**/build/reports/jacoco/**/jacoco*.xml`




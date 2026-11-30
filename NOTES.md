# MED - 101

17 tests unitaires lancé depuis les classes ServiceEmpruntTest, GrilleTarifaireTest, CalculateurPenalitesTest, LettreRelanceTest
3 tests d'intégrations lancé depuis les classes ScenarioQuotaIT et EmpruntRepositoryJdbcIT qui ne s'éxécutent pas à cause des tests unitaires échoués

[ERROR] Failures: 
[ERROR]   ServiceEmpruntTest.un_dvd_est_emprunte_pour_une_semaine:40 expected: <2026-12-07> but was: <2026-12-08>
[ERROR]   ServiceEmpruntTest.un_livre_est_emprunte_pour_trois_semaines:26 expected: <2026-12-21> but was: <2026-12-22>
[ERROR]   ServiceEmpruntTest.une_bd_est_empruntee_pour_deux_semaines:33 expected: <2026-12-14> but was: <2026-12-15>
[ERROR] Errors: 
[ERROR]   GrilleTarifaireTest.charge_la_grille_officielle_depuis_le_fichier_de_configuration:16 » IllegalState Configuration introuvable dans le classpath : /penalites.properties
[INFO] 
[ERROR] Tests run: 17, Failures: 3, Errors: 1, Skipped: 0

# MED - 102

les tests cherche un fichier inexistant penalites.properties alors que le fichier s'appelle Penalies.properties
Linux utilise des \ au lieu des /
Camille a changé le nom du fichier pour harmoniser le nommage des fichiers de configuration

# MED - 103

| L'emprunt a lieu le… | Date de retour calculée par le service | Date attendue par le test | Vert ou rouge ? |
|---|---|---|---|
| jeudi 26 novembre 2026 | 2026-12-22 | 2026-12-17 | rouge |
| lundi 23 novembre 2026 | 2026-12-22 | 2026-12-14 | rouge |

Les tests échouent les lundi
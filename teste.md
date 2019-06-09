
Skip to content
Pull requests
Issues
Marketplace
Explore
@karinawie

1
0

    0

karinawie/PAD-UFSM
Code
Pull requests 0
Projects 0
Wiki
Security
Insights
Settings
PAD-UFSM/exitpgbench
@karinawie karinawie Update and rename pgbench to exitpgbench eacbd65 on Nov 12, 2018
20 lines (15 sloc) 918 Bytes
drop table pgbench_accounts, pgbench_branches, pgbench_history, pgbench_tellers;
pgbench -i -s 10 moodle -U moodle
pgbench -c 20 -j 2 -T 120 moodle -U moodle -n >> exitpgbench.txt

drop table pgbench_accounts, pgbench_branches, pgbench_history, pgbench_tellers;
pgbench -i -s 10 moodle -U moodle
pgbench -c 40 -j 2 -T 120 moodle -U moodle -n >> exitpgbench.txt

drop table pgbench_accounts, pgbench_branches, pgbench_history, pgbench_tellers;
pgbench -i -s 10 moodle -U postgres
pgbench -c 80 -j 2 -T 120 moodle -U postgres -n >> exitpgbench.txt

drop table pgbench_accounts, pgbench_branches, pgbench_history, pgbench_tellers;
pgbench -i -s 10 moodle -U postgres
pgbench -c 160 -j 2 -T 120 moodle -U postgres -n >> exitpgbench.txt

drop table pgbench_accounts, pgbench_branches, pgbench_history, pgbench_tellers;
pgbench -i -s 10 moodle -U postgres
pgbench -c 280 -j 2 -T 120 moodle -U postgres -n >> exitpgbench.txt

    © 2019 GitHub, Inc.
    Terms
    Privacy
    Security
    Status
    Help

    Contact GitHub
    Pricing
    API
    Training
    Blog
    About


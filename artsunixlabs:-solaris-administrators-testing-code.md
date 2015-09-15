
Last updated Yesterday, by Arturo Saucedo
Feedicon    
Solaris 11.3 Beta and JAVA QUIZ for Solaris Student Administrators (Wiki)


    oradba@Solaris11:~/java$ java solaris11pkg 


     ***************************************************

        artsunixlabs 

        Sysadmin Quiz 1.0 

        Program will test student skill in Solaris11 

     ***************************************************

     Entering Packaging Test..... 

    1. 1_ How you check the history of a package called snort pkg history snort

     System - The question was --> 1_ How you check the history of a package called snort 
     User - Your answer was --> pkg history snort 
     System - The Answer is --> pkg history snort 
     System - Now try to execute it in solaris11 --> pkg history snort
     Wait Here for the standard output of the command.....

    START                    OPERATION                CLIENT             OUTCOME
    2015-06-22T15:46:02      set-property             transfer module    Succeeded
    2015-06-22T15:46:02      image-create             transfer module    Succeeded
    2015-06-22T15:46:03      add-publisher            transfer module    Succeeded
    2015-06-22T15:46:03      refresh-publishers       transfer module    Succeeded
    2015-06-22T15:46:16      rebuild-image-catalogs   transfer module    Succeeded
    2015-06-22T15:46:22      set-property             transfer module    Succeeded
    2015-06-22T15:46:23      install                  transfer module    Succeeded
    2015-06-22T16:02:30      update-publisher         transfer module    Succeeded
    2015-08-12T22:43:22      uninstall                transfer module    Succeeded
    2015-08-12T22:44:22      fix                      pkg                Succeeded
    2015-08-12T22:59:41      install                  pkg                Succeeded
    2015-08-12T22:59:43      refresh-publishers       pkg                Succeeded
    2015-08-12T22:59:59      rebuild-image-catalogs   pkg                Succeeded
    2015-08-13T02:09:56      install                  pkg                Succeeded
    2015-08-13T02:13:34      install                  pkg                Failed
    2015-08-13T02:13:58      install                  pkg                Succeeded
    2015-08-13T13:20:07      install                  pkg                Succeeded
    2015-08-18T00:55:51      add-publisher            pkg                Failed
    2015-08-18T01:04:18      add-publisher            pkg                Failed
    2015-08-18T01:33:16      add-publisher            pkg                Failed
    2015-08-18T01:37:46      add-publisher            pkg                Failed
    2015-08-18T01:38:50      add-publisher            pkg                Succeeded
    2015-08-18T01:38:53      refresh-publishers       pkg                Succeeded
    2015-08-18T01:38:55      rebuild-image-catalogs   pkg                Succeeded
    2015-08-18T02:47:52      update                   pkg                Failed
    2015-08-18T02:48:22      update                   pkg                Failed
    2015-08-18T03:48:50      update                   pkg                Failed
    2015-08-18T03:49:14      update                   pkg                Failed
    2015-08-18T15:53:06      install                  pkg                Failed
    2015-08-18T15:54:43      install                  pkg                Succeeded
    2015-08-18T18:45:56      refresh-publishers       pkg                Succeeded
    2015-08-18T18:46:19      rebuild-image-catalogs   pkg                Succeeded
    2015-08-18T18:48:15      uninstall                pkg                Succeeded
    2015-08-18T19:17:25      install                  pkg                Succeeded
    2015-08-18T21:00:54      install                  pkg                Failed
    2015-08-18T21:01:48      install                  pkg                Failed
    2015-08-18T21:02:09      install                  pkg                Failed
    2015-08-18T21:02:34      install                  pkg                Failed
    2015-08-18T23:58:08      refresh-publishers       pkg                Failed
    2015-08-20T15:23:28      install                  pkg                Failed
    2015-08-20T15:23:29      refresh-publishers       pkg                Failed
    2015-08-20T15:23:35      install                  pkg                Failed
    2015-08-20T15:23:36      refresh-publishers       pkg                Failed
    2015-08-20T23:01:09      install                  pkg                Failed
    2015-08-20T23:01:10      refresh-publishers       pkg                Failed
    2015-08-20T23:26:59      install                  pkg                Succeeded
    2015-08-21T00:44:04      install                  pkg                Succeeded
    2015-08-21T13:16:13      install                  pkg                Failed
    2015-08-21T13:16:14      refresh-publishers       pkg                Failed
    2015-08-21T15:48:04      install                  pkg                Failed
    2015-08-21T15:48:58      install                  pkg                Succeeded
    2015-08-21T15:50:17      install                  pkg                Succeeded
    2015-08-21T15:58:28      revert                   pkg                Failed
    2015-08-21T15:59:38      uninstall                pkg                Failed
    2015-08-21T16:00:54      uninstall                pkg                Failed
    2015-08-21T16:01:20      uninstall                pkg                Failed
    2015-08-21T16:01:29      revert                   pkg                Failed
    2015-08-21T16:02:52      uninstall                pkg                Failed
    2015-08-21T16:03:01      install                  pkg                Succeeded
    2015-08-21T16:05:43      uninstall                pkg                Succeeded
    2015-08-21T16:09:51      uninstall                pkg                Failed
    2015-08-21T16:13:33      uninstall                pkg                Succeeded
    2015-08-22T17:16:53      install                  pkg                Failed
    2015-08-22T17:16:54      refresh-publishers       pkg                Failed
    2015-08-22T17:19:58      install                  pkg                Failed
    2015-08-22T17:19:59      refresh-publishers       pkg                Failed
    2015-08-22T19:04:42      install                  pkg                Succeeded
    2015-08-22T19:38:40      install                  pkg                Succeeded
    2015-08-23T18:07:22      install                  pkg                Succeeded
    2015-08-24T00:26:52      install                  pkg                Failed
    2015-08-24T00:26:55      refresh-publishers       pkg                Failed
    2015-08-24T00:28:41      install                  pkg                Succeeded
    2015-08-24T00:31:48      install                  pkg                Succeeded
    2015-08-24T00:33:18      install                  pkg                Failed
    2015-08-24T00:34:04      install                  pkg                Succeeded
    2015-08-24T00:35:22      install                  pkg                Failed
    2015-08-24T00:35:34      install                  pkg                Failed
    2015-08-24T00:35:41      install                  pkg                Failed
    2015-08-24T00:36:33      install                  pkg                Failed
    2015-08-24T00:37:28      install                  pkg                Failed
    2015-08-24T00:37:52      install                  pkg                Succeeded
    2015-08-24T15:02:03      install                  pkg                Succeeded
    2015-08-24T16:31:22      install                  pkg                Failed
    2015-08-24T16:31:28      install                  pkg                Succeeded
    2015-08-29T19:03:56      install                  pkg                Succeeded
    2015-08-29T22:02:01      install                  pkg                Succeeded
    2015-08-30T22:25:26      refresh-publishers       pkg                Succeeded
    2015-08-30T22:25:42      rebuild-image-catalogs   pkg                Succeeded
    2015-08-30T22:42:24      refresh-publishers       pkg                Succeeded
    2015-08-30T22:42:37      rebuild-image-catalogs   pkg                Succeeded
    2015-09-03T21:06:11      install                  pkg                Succeeded
    2015-09-06T00:50:59      exact-install            pkg                Failed
    2015-09-06T02:13:25      install                  pkg                Succeeded
    2015-09-06T18:49:55      freeze                   pkg                Succeeded
    2015-09-06T18:49:56      rebuild-image-catalogs   pkg                Succeeded
    2015-09-06T18:49:59      install                  pkg                Failed
    2015-09-06T22:03:16      install                  pkg                Failed
    2015-09-07T17:50:21      install                  pkg                Succeeded
    2015-09-07T19:26:25      install                  pkg                Succeeded
    2015-09-07T21:23:51      install                  pkg                Succeeded
    2015-09-08T22:32:03      install                  pkg                Failed
    2015-09-08T22:33:15      install                  pkg                Failed
    2015-09-11T17:09:50      install                  pkg                Failed
    2015-09-11T17:12:38      add-publisher            pkg                Succeeded
    2015-09-11T17:12:40      refresh-publishers       pkg                Succeeded
    2015-09-11T17:12:42      rebuild-image-catalogs   pkg                Succeeded
    2015-09-11T17:13:44      install                  pkg                Succeeded
    2015-09-11T20:03:02      install                  pkg                Failed
    2015-09-11T20:03:34      install                  pkg                Failed
    2015-09-11T20:03:56      install                  pkg                Failed
    2015-09-11T20:35:03      install                  pkg                Failed
    2015-09-11T20:37:14      install                  pkg                Failed
    2015-09-11T20:38:02      install                  pkg                Failed
    2015-09-11T21:19:56      install                  pkg                Succeeded
    2015-09-11T21:59:18      install                  pkg                Succeeded
    2015-09-13T17:08:00      uninstall                pkg                Succeeded
    Here is the standard error of the command (if any):



      - routines
        - modifications to the underlying science happen here
        - one file per function
          - "definition functions" fd_
          - "wrapper functions" fw_ making it more convenient to access frequently used sequences of "definition functions"

        - header of each file
          - which terms of use apply
          - revision history
          - documentation: what does the file do
          - dependencies (R libs, OS libs)
          - inputs
          - outputs

      - use case#1
        - in\_gold
          - in general: keep data separate from project folder
          - "gold-files" for input
          - if applicable, separate file for terms of use (e.g., third party IP)

        - out\_gold
          - in general: keep data separate from project folder
          - "gold-files" for outputs

        - work
          - contains workflow templates for specific project, such as ERF
          - only workflow template has to be modified to run a different aircraft / site
          - "workflow templates" tw_
            - currently
              - space domain: airborne workflow
              - time domain: tower workflow

          - header of each file
            - which terms of use apply
            - revision history
            - documentation: what does the file do
            - dependencies (R libs, OS libs)
            - inputs
            - outputs

      - use case#2…

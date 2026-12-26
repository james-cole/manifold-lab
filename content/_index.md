---
# Leave the homepage title empty to use the site title
title: 
# date: 2022-10-24
type: landing

sections:
  - block: markdown
    id: intro
    content:
      title: | 
        # Welcome to the MANIFOLD Lab
      image:
        filename: 'manifold_logo_2026.jpg'
      text: |

        <!-- <center>{{< figure library="true" src="manifold_logo_2026.png" title="" alt="MANIFOLD logo" width=600 >}}</center> -->
        <center>{{< figure library="true" src="manifold_logo_2026.png" title="" alt="MANIFOLD logo" width=600 >}}</center>
    

        ## {{< icon name="question-circle" pack="far" >}} About the lab
        Welcome to the website of the Machine-learning Artificial Intelligence Neuro Imaging Focusing on Longevity & Dementia (MANIFOLD) Laboratory. We are based at University College London, part of the [UCL Hawkes Institute](https://www.ucl.ac.uk/hawkes-institute), formerly the Centre for Medical Image Computing (CMIC), and the [Dementia Research Centre (DRC)](https://www.ucl.ac.uk/drc/) at the Queen Square Institute of Neurology.

        ## {{< icon name="rocket" pack="fas" >}} Mission Statement
        Our goal is to further our understanding of how the brain ages and how this affects risk of cognitive decline, neurodegenerative diseases and dementia. We do this using advanced statistics, machine learning and AI methods to analyse neuroimaging data, alongside genetic, cognitive, clinical, biological and behavioural information – taking a big-data science approach to help translate computational methods into the clinic for people with age-associated cognitive decline, dementia and related conditions.

        <center>{{< figure library="true" text-align="center" src="lab_beliefs_poster.png" title="" alt="Lab beliefs" width=450 >}}</center>

        <center>{{< figure library="true" src="Hawkes-DRC_logo_2026.png" title="" alt="UCL Hawkes DRC logos" width=600 >}}</center>

    design:
      columns: '1'

  - block: people
    id: people
    content:
      title: Meet the Team
      user_groups:
          - Principal Investigators
          - Researchers
          - PhD Students
          - Alumni
          - Visitors
          - In memory
      sort_by: Params.last_name
      sort_ascending: true
    design:
      show_interests: true
      show_role: true
      show_social: true

  - block: markdown
    content:
      title: "Interested in joining the lab?"
      text: |
        As of November 2026, there are no vacancies in the lab. Due to the increasing volume of enquiries, we may be unable to respond individually to speculative applications regarding PhD or internship opportunities.

        For potential PhD students, applications are usually handled centrally by UCL, not via individual academic staff. We recommend exploring UCL's Centres for Doctoral Training (CDTs) or Doctoral Training Programs (DTPs). More information [here](https://www.ucl.ac.uk/study/prospective-students/graduate/funded-research-opportunities). If we do obtain direct funding for a PhD studentship, this would typically be advertised on www.findaphd.com and via social media; we do not accept self-funded students.

        For Research Fellow roles and similar post-doctoral positions, we would advertise on the [UCL recruitment page](https://www.ucl.ac.uk/work-at-ucl/search-ucl-jobs) and on www.jobs.ac.uk.

        For short-term internships (whether remote or in person), unfortunately we are unable to support these outside of a formal accredited scheme. 

         {{< icon name="earth-europe" pack="fas" >}} Research visitors. We are open to hosting visiting research from academic institutions around the world. 

  - block: features
    content:
      title: Lab expertise
      items:
      - name: Statistics
        icon_pack: fas
        icon: chart-line
      - name: Machine Learning
        icon_pack: fas
        icon: cogs
      - name: Artificial Intelligence
        icon_pack: fas
        icon: robot
      - name: Dementia
        icon_pack: fas
        icon: brain
      - name: Ageing
        icon_pack: fas
        icon: stopwatch
      - name: Imaging
        icon_pack: fas
        icon: magnet
      
  - block: collection
    id: post
    content:
      title: News
      text: ""
      count: 3
      filters:
        folders:
          - post
    sort_by: 'Date'
    sort_ascending: false
    design:
      view: card
      columns: '2'

  - block: portfolio
    id: project
    content:
      title: Projects
      filters:
        folders:
          - project
      default_button_index: 0
      buttons:
        - name: All
          tag: '*'
        - name: Brain Age
          tag: Brain Age
        - name: Dementia
          tag: Dementia
        - name: Machine Learning
          tag: Machine Learning
        - name: Deep Learning
          tag: Deep Learning
        - name: Neuroimaging
          tag: Neuroimaging
        - name: Multimodal
          tag: Multimodal

    design: 
      columns: '2'
      view: masonry
      flip_alt_rows: false

  - block: collection
    id: publication
    content:
      title: Recent publications
      page_type: publication
      count: 5
      filters:
        tag: selected
      sort_by: date
      sort_ascending: false
    design:
      view: citation
      columns: "2"
    
  - block: markdown
    content:
      title: More publications
      subtitle: ''
      text: |
        Explore our full list of machine learning and neuroimaging research.

        [View All Publications →](publication/)
    design:
      columns: '1'

  - block: tag_cloud
    content: 
      title: Popular topics
    design:
      columns: '2'

  - block: contact
    id: contact
    content: 
      title: Contact
      text: |
        <center>{{< figure library="true" src="MANIFOLD lab small logo 2026.png" title="" alt="MANIFOLD logo" width=200 >}}</center>
      email: james.cole@ucl.ac.uk
      #phone: 888 888 88 88
      address:
        street: 90 High Holborn
        city: London
        region: ''
        postcode: 'WC1V 6LJ'
        country: United Kingdom
        country_code: UK
      coordinates:
        latitude: '51.518'
        longitude: '-0.118'
      directions: 1st floor UCL Engineering
      office_hours: ''
      # appointment_url: 'https://calendly.com'
      #contact_links:
      #  - icon: comments
      #    icon_pack: fas
      #    name: Discuss on Forum
      #    link: 'https://discourse.gohugo.io'
    
      # Automatically link email and phone or display as text?
      autolink: true
    
      # Email form provider
      # form:
      #   provider: netlify
      #   formspree:
      #     id:
      #   netlify:
      #     # Enable CAPTCHA challenge to reduce spam?
      #     captcha: false
    design:
      columns: '2'
    
---

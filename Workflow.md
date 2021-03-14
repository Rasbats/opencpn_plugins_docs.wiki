### site.yml ###

    site:
      title: Local Preview
      start_page: OpenCPN:plugins-guide:index
    content:
      sources:
       - url: .
     branches: HEAD
       - url: https://github.com/Rasbats/opencpn_plugins.git
     #https://pagure.io/fedora-docs/release-docs-home.git
     branches: main
       
    ui:
      bundle:
    url: https://github.com/Rasbats/opencpn_plugins_docs/raw/main/ui-bundle.zip
    snapshot: true
      default_layout: with_menu
    output:
      clean: true
      dir: ./public
      destinations:
      - provider: archive
    runtime:
      pull: true
      cache_dir: ./cache
    
From this file it is possible to see where the data is coming from.


    url: https://github.com/Rasbats/opencpn_plugins.git

This pulls in the actual content for the website.


    url: https://github.com/Rasbats/opencpn_plugins_docs/raw/main/ui-bundle.zip

This provides the 'look and feel' for the website.
# Migration plan

Lists of works not to be migrated, collections not to be migrated, and collections that don't need to roundtrip can be found in [import.rake](https://github.com/sul-dlss/hungry-hungry-hippo/blob/main/lib/tasks/import.rake).

## Requirements to begin migration steps outlined below
1. Amy has indicated that the required development work has been completed and is in production.
1. Amy has indicated that all draft objects have been accounted for (discarded, deposited, or added to the list above so they aren't migrated during the main migration).
1. Communication has been sent to users regarding the migration and expected downtime. 

## Preparation
1. Enable H2 feature flags and deploy:
```
# feature flag
merge_stanford_and_organization: true
document_type: true
no_citation_status_note: true
map_related_links_to_resources: true
```
1. Fix H2 version mismatches for all that are "fixed missing mimetype", "document type", or "embargo released" and only mismatched by a single version:
```
client = Dor::Services::Client.configure(url: Settings.dor_services.url, token: Settings.dor_services.token)
FIXABLE_DESCRIPTIONS = ['Add missing mimetype information', 'embargo released']
DOC_TYPE = 'https://cocina.sul.stanford.edu/models/document'
ALLOWED_MISMATCHES = [
'druid:zf117dn1545',
'druid:hr045dx8661',
'druid:cv716pj4036',
'druid:qf607jx7303',
'druid:xp266bh6905',
'druid:ds802wk2338',
'druid:gn763fy5865',
'druid:yj017kq3463',
'druid:cf476zq2912',
'druid:nj914nx9540',
'druid:cg185zq8485',
'druid:yr775yn6440',
'druid:ng474qg6723',
'druid:qr750jf7582',
'druid:bv073wy1736',
'druid:jn007rf5107'
]
Work.joins(:head).where('head.state': ['deposited', 'purl_reserved']).find_each do |w|
  version_status = client.object(w.druid).version.status
  # Do not update if mismatched by > 1 version unless allowed
  next unless version_status.version.to_i == w.head.version+1 || ALLOWED_MISMATCHES.include?(w.druid)

  cocina_obj = client.object(w.druid).find_lite(structural: false, description: false)

  next unless cocina_obj.type == DOC_TYPE || FIXABLE_DESCRIPTIONS.include?(version_status.version_description) || ALLOWED_MISMATCHES.include?(w.druid)

  puts "#{w.druid} from #{w.head.version} to #{version_status.version.to_i}"
  w.head.update!(version: version_status.version.to_i)
end
```

## Collection testing
1. On H2, generate `collections_cocina.jsonl`: 
```
druids = Collection.joins(:head).where('head.state': ['deposited']).pluck(:druid)
File.open('collections_cocina.jsonl', 'w') do |f|
  Parallel.each_with_index(druids, in_processes: 4, finish: -> (item, i, result) { f.write("#{result}\n") }) do |druid, i|
    puts "#{druid} (#{i + 1} in worker #{Parallel.worker_number})"
    coll = Collection.find_by(druid:)
    c = CocinaGenerator::CollectionGenerator.generate_model(collection_version: coll.head)
    c.to_json
  rescue StandardError => e
    Honeybadger.notify(e)
  end
end
```
1. Copy `collections_cocina.jsonl` from H2 to H3.
1. Run test:
```
RAILS_ENV=production bin/rake import:test_collections
```

## Collection migration
1. Disable H2 email notifications by setting `perform_deliveries: false` and re-deploying.
1. Enable H2 maintenance page.
1. Redeposit every collection that is (1) not a skipped collection, (2) not a skip roundtrip collection and (3) is in deposited state:
```
collections = Collection.joins(:head).where('head.state': 'deposited').where.not(druid: NO_MIGRATE_COLLECTIONS + SKIP_ROUNDTRIP_COLLECTIONS)
collections.find_each do |collection|
  new_version = NewCollectionVersionService.dup(collection.head, increment_version: true, save: true, version_description: 're-deposit to update cocina')
  DepositCollectionJob.perform_later(new_version)
end
```
1. Wait until deposit is complete: `collections.all? {|collection| collection.reload.head.deposited?}`
1. On H2, generate `collections.json`:
```
NO_MIGRATE_COLLECTIONS = [...]
collections = Collection.joins(:head).where('head.state': 'deposited').where.not(druid: NO_MIGRATE_COLLECTIONS)
collections_json = collections.map do |collection|
  collection.as_json(include: [:creator, :depositors, :reviewed_by, :managed_by]).tap do |collection_hash|
    # Map H2 license ids to URIs
    ['required_license', 'default_license'].each do |field|
      next if (license_id = collection_hash[field]).blank?
      collection_hash[field] = License.find(license_id).uri
    end
  end
end
File.write('collections.json', JSON.pretty_generate(collections_json))
```
1. Disable H3 email notifications by setting and redeploying:
```
notifications:
  enabled: false
```
1. Copy `collections.json` from H2 to H3.
1. Import collections into H3:
```
RAILS_ENV=production bin/rake import:collections
```

## Work testing
1. On H2, generate `works_cocina.jsonl`: 
```
druids = Work.joins(:head).where('head.state': ['deposited', 'purl_reserved']).pluck(:druid)
File.open('works_cocina.jsonl', 'w') do |f|
  Parallel.each_with_index(druids, in_processes: 4, finish: -> (item, i, result) { f.write("#{result}\n") }) do |druid, i|
    puts "#{druid} (#{i + 1} in worker #{Parallel.worker_number})"
    w = Work.find_by(druid:)
    c = CocinaGenerator::DROGenerator.generate_model(work_version: w.head, cocina_obj: Repository.find(w.druid))
    c.to_json
  rescue StandardError => e
    Honeybadger.notify(e)
  end
end
```
1. Copy `works_cocina.jsonl` from H2 to H3.
1. Run test:
```
RAILS_ENV=production bin/rake import:test_works
```

## Work migration
1. Redeposit every work that is (1) not in skipped collection, (2) not a skipped work, (3) there is not a version mismatch, and (4) is in the deposit or purl_reserved state:
```
NO_MIGRATE_COLLECTIONS = [...]
NO_MIGRATE_WORKS = [...]
client = Dor::Services::Client.configure(url: Settings.dor_services.url, token: Settings.dor_services.token)
druids = []
Work.joins(:head, :collection).where('head.state': ['deposited', 'purl_reserved']).where.not(druid: NO_MIGRATE_WORKS).where.not('collection.druid': NO_MIGRATE_COLLECTIONS).find_each do |work|
  version = client.object(work.druid).version.current.to_i
  druids << work.druid if version == work.head.version
end

druids.each do |druid|
  puts druid
  work = Work.find_by(druid:)
  head = work.head
  if ['Software/Code', 'Video', 'Sound'].any? {|subtype| work.head.subtype&.include?(subtype)}
    if (index = head.subtype.index('Software/Code'))
      head.subtype[index] = 'Software'
    end
    if (index = head.subtype.index('Video'))
      head.subtype[index] = 'Video recording'
    end
    if (index = head.subtype.index('Sound'))
      head.subtype[index] = 'Sound recording' if head.work_type != 'music'
    end
    head.subtype = head.subtype.uniq
    head.save!
  end

  new_version = NewVersionService.dup(head, increment_version: true, save: true, version_description: 're-deposit to update cocina')
  DepositJob.perform_later(new_version)
end
```
1. Wait until works are deposited: `works.all? {|work| work.reload.head.deposited?}`
1. Enable H2 email notifications by setting `perform_deliveries: true` and re-deploying.
1. Remove H2 maintenance page.
1. On H2, generate `works.json`:
```
NO_MIGRATE_COLLECTIONS = [...]
NO_MIGRATE_WORKS = [...]
client = Dor::Services::Client.configure(url: Settings.dor_services.url, token: Settings.dor_services.token)
works = []
Work.joins(:head, :collection).where('head.state': ['deposited', 'purl_reserved']).where.not(druid: NO_MIGRATE_WORKS).where.not('collection.druid': NO_MIGRATE_COLLECTIONS).find_each do |work|
  version = client.object(work.druid).version.current.to_i
  works << work if version == work.head.version
end

works_json = works.map {|work| work.as_json(include: [:owner, :collection, :head])}
File.write('works.json', JSON.pretty_generate(works_json))
```
1. Copy `works.json` from H2 to H3.
1. Import collections into H3:
```
RAILS_ENV=production bin/rake import:works
```
1. Enable H3 email notifications

## Cleanup
1. Switch sdr.stanford.edu to H3.
1. Redirect sdr20.stanford.edu to sdr.stanford.edu.

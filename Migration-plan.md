1. Enable H2 feature flags.
1. TODO: Fix version mismatch for all that are "fixed missing mimetype", "document type", or "embargo released".
1. Perform collection roundtripping test:
   1. On H2, generate `collections_cocina.jsonl`:
```
File.open('collections_cocina.jsonl', 'w') do |f|
  Collection.joins(:head).where('head.state': ['deposited']).find_each.with_index do |coll, i|
    puts "#{coll.druid} (#{i + 1})"
    c = CocinaGenerator::CollectionGenerator.generate_model(collection_version: coll.head)
    f.write("#{c.to_json}\n")
  end
end
```
   2. Copy `collections_cocina.jsonl` from H2 to H3.
   3. Run test:
```
RAILS_ENV=production bin/rake import:test_collections
```
1. TODO: For every collection that is not a skipped collection or a skip roundtrip collection and is in deposited state, redeposit.
1. Migration collections:
   1. On H2, generate `collections.json`:
```
NO_MIGRATE_COLLECTIONS = [...]
SKIP_ROUNDTRIP_COLLECTIONS = [...]
collections = Collection.joins(:head).where('head.state': 'deposited').where.not(druid: NO_MIGRATE_COLLECTIONS + SKIP_ROUNDTRIP_COLLECTIONS)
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
   1. Copy `collections.json` from H2 to H3.
   1. Import collections into H3:
```
RAILS_ENV=production bin/rake import:collections
```
1. Generate collection.json and run import:collections task.
1. Redeposit works in H2 that are in deposited or purl_reserved state and for which there is not a version mismatch.

TBD: "druid:sy932cg0335" <--- Has a changed APO

